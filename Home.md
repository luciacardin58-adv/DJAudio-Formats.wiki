Welcome to the DJAudio-Formats wiki!
<html><head></head><body><h1>Audio File Reading</h1>
<p>How PharoDJApp opens an audio file, learns what is in it, and turns it into samples.</p>
<p>The design follows JUCE: an abstract <code>AudioFormat</code> that dispatches on file extension, a value object holding what the header said, and a downsampled peak summary for drawing. Pharo has no streaming reader, so where JUCE hands you an <code>AudioFormatReader</code> you can pull from, we read the header into a standalone object and load samples in one go.</p>
<h2>Class map</h2>

Class | Role
-- | --
DJAudioFormat | abstract base, format dispatch, shared binary reads
DJAiffAudioFormat | AIFF and AIFC
DJWavAudioFormat | WAV
DJAudioFileInfo | what the header said: rate, depth, channels, length, tags
DJAudioThumbnail | min/max peak summary for waveform drawing
DJAudioFileGenerator | abstract test-file writer
DJAiffGenerator, DJWavGenerator | concrete generators, tests only


<p>All in package <code>DJAudio-Formats</code>, tagged <code>Readers</code>, <code>Thumbnail</code>, <code>Helpers</code> and <code>Tests</code>.</p>
<blockquote>
<p>This page documents the AIFF path, which is the one reviewed in detail. <code>DJWavAudioFormat</code> and <code>DJWavGenerator</code> follow the same contracts but their internals are not covered here.</p>
</blockquote>
<hr>
<h2>Using it</h2>
<h3>Read a header</h3>
<pre><code class="language-smalltalk">| reference format info |
reference := '/Users/music/track.aiff' asFileReference.
format := DJAudioFormat new formats
	          detect: [ :each | each canHandleFile: reference ]
	          ifNone: [ nil ].
info := format readInfoFrom: reference.

info sampleRate.          "48000.0"
info bitsPerSample.       "24"
info numChannels.         "1"
info channelDescription.  "'Mono'"
info lengthInSamples.     "144000"
info durationInSeconds.   "3"
info bitrateKbps.         "1152"
info title.               "from the NAME chunk, else the filename"
info artist.              "from the AUTH chunk, else ''"
</code></pre>
<p><code>readInfoFrom:</code> answers <code>nil</code> if the file will not parse. Always check.</p>
<h3>Read samples</h3>
<pre><code class="language-smalltalk">| samples |
samples := format readSamplesFrom: reference info: info.
</code></pre>
<p>A <code>Float32Array</code> of mono-mixed samples in -1.0 to 1.0, one entry per frame. Channels are summed and divided by the channel count, so a stereo file answers half as many entries as it has samples.</p>
<p>This loads the whole file into memory. A five minute stereo track at 44.1 kHz is about 13 million floats, roughly 53 MB. Fork it.</p>
<h3>Draw a waveform</h3>
<pre><code class="language-smalltalk">| thumbnail |
thumbnail := DJAudioThumbnail fromFile: '/Users/music/track.aiff'.
thumbnail peaksForColumns: 800.
</code></pre>
<p><code>fromFile:</code> does the whole chain: detect format, read info, read samples, compute peaks.</p>
<h3>Both at once</h3>
<p><code>DJAudioThumbnail</code> and <code>DJOnsetEnvelope</code> both want the same sample array. Read it once:</p>
<pre><code class="language-smalltalk">| samples info |
info := format readInfoFrom: reference.
samples := format readSamplesFrom: reference info: info.

thumbnail := DJAudioThumbnail new computeFrom: samples; yourself.
envelope := DJOnsetEnvelope on: samples rate: info sampleRate.
</code></pre>
<p>Calling <code>DJAudioThumbnail fromFile:</code> and then building an envelope separately decodes the file twice.</p>
<hr>
<h2>DJAudioFileInfo</h2>
<p>A value object, the Pharo equivalent of the public fields on JUCE's <code>AudioFormatReader</code>. It carries no behaviour beyond derived accessors.</p>
<p>Technical fields: <code>sampleRate</code>, <code>bitsPerSample</code>, <code>numChannels</code>, <code>lengthInSamples</code>, <code>usesFloatingPoint</code>, <code>filePath</code>.</p>
<p>Location fields: <code>dataOffset</code> and <code>dataSize</code>, the byte offset and length of the PCM payload. These exist so the header parse can skip the audio and <code>readSamplesFrom:info:</code> can seek straight to it later.</p>
<p>Tags live in a <code>metadata</code> Dictionary with string keys, reached through <code>title</code>, <code>artist</code> and <code>bpm</code>. <code>title</code> falls back to the basename when no tag was found, which is why the browser always has something to display.</p>
<p>Derived: <code>durationInSeconds</code> (<code>lengthInSamples / sampleRate</code>, a Fraction), <code>duration</code> (a <code>Duration</code>), <code>bitrateKbps</code>, <code>channelDescription</code>.</p>
<p>Defaults on <code>initialize</code> are 44100 Hz, 16 bit, stereo, zero length. A parse that sets nothing still answers a usable object, which is why a partly-parsed file can look plausible. Check for <code>nil</code> from <code>readInfoFrom:</code> rather than trusting the fields.</p>
<hr>
<h2>DJAudioFormat</h2>
<h3>Dispatch</h3>
<pre><code class="language-smalltalk">formats  ^ { DJAiffAudioFormat new . DJWavAudioFormat new }

canHandleFile: aFileReference
	| ext |
	ext := aFileReference extension asLowercase.
	^ self fileExtensions anySatisfy: [ :e | e = ('.' , ext) ]
</code></pre>
<p>Extension only, matching <code>AudioFormat::canHandleFile</code>. No magic-number sniffing, so a mislabelled file gets sent to the wrong reader and fails at parse time rather than at dispatch time.</p>
<p>Note that <code>fileExtensions</code> answers strings <strong>with</strong> the leading dot (<code>#('.aif' '.aiff')</code>), and <code>canHandleFile:</code> rebuilds the dot to compare. Adding a format means matching that convention.</p>
<p>Subclass responsibilities: <code>fileExtensions</code>, <code>formatName</code>, <code>readInfoFrom:</code>.</p>
<h3>Shared binary reads</h3>
<p><code>readFourCC:</code> reads four bytes as a String, the chunk identifiers that both RIFF and IFF are built from. <code>readLittleEndian16:</code> and <code>readLittleEndian32:</code> serve the WAV side. The AIFF reader adds big-endian equivalents of its own.</p>
<h3>Sample decoding</h3>
<pre><code class="language-smalltalk">readSamplesFrom: aFileReference info: info
	channels := info numChannels.
	bytesPerSample := info bitsPerSample + 7 // 8.
	divisor := channels * (2 raisedTo: info bitsPerSample - 1) asFloat.
	frames := info dataSize // (channels * bytesPerSample).
	...
</code></pre>
<p>Three things to understand here.</p>
<p><code>bitsPerSample + 7 // 8</code> rounds up to whole bytes, so 20-bit packs into 3.</p>
<p>The <code>divisor</code> folds two operations into one: normalising by full scale and averaging the channels. Sum every channel of a frame, divide by <code>channels * 2^(bits-1)</code>, and you have a mono value in -1.0 to 1.0 without a separate averaging step.</p>
<p><code>frames</code> comes from <code>dataSize</code>, not from <code>lengthInSamples</code> in the header. The payload is the authority on how much audio is actually there; the header field can disagree with it on a truncated file.</p>
<p>The stream is closed in an <code>ensure:</code> block, so a malformed file does not leak a handle.</p>
<p><strong>This path assumes integer PCM.</strong> <code>info usesFloatingPoint</code> is read from the header and then ignored. A 32-bit float WAV decodes as garbage.</p>
<h3>Peak reduction</h3>
<pre><code class="language-smalltalk">peaksFrom: samples buckets: aCount
</code></pre>
<p>Reduces samples to <code>aCount</code> min/max pairs, one per display bar. Answers <code>Array</code> of two-element <code>Array</code>s, <code>{ lo . hi }</code>.</p>
<p>Be careful: this is <strong>not</strong> the representation <code>DJAudioThumbnail</code> uses. The thumbnail stores <code>Point</code>s, reached with <code>pair x</code> and <code>pair y</code>. Two peak formats coexist in the package. <code>peaksFrom:buckets:</code> is used by the AIFF test; the thumbnail is what the UI draws.</p>
<hr>
<h2>DJAiffAudioFormat</h2>
<h3>The container</h3>
<p>AIFF is IFF: a <code>FORM</code> wrapper containing typed chunks, big-endian throughout. WAV is RIFF, the same idea little-endian, which is why the two readers share a shape but no byte-level code.</p>
<pre><code>FORM &lt;size&gt; AIFF
  COMM &lt;18&gt;  channels, frames, bit depth, 80-bit sample rate
  SSND &lt;n&gt;   offset, blockSize, then PCM
  NAME &lt;n&gt;   title
  AUTH &lt;n&gt;   artist
  ANNO &lt;n&gt;   free text
</code></pre>
<h3>The parse loop</h3>
<pre><code class="language-smalltalk">parseAIFF: aStream into: info
	self readFormHeaderFrom: aStream.
	[ aStream atEnd ] whileFalse: [
		self readNextChunkFrom: aStream into: info ]
</code></pre>
<p>Each iteration reads a four-character identifier and a 32-bit size, dispatches on the identifier, then handles padding:</p>
<pre><code class="language-smalltalk">(chunkSize odd and: [ aStream atEnd not ]) ifTrue: [ aStream skip: 1 ]
</code></pre>
<p>IFF pads every odd-sized chunk to an even boundary. Forget that one byte and every subsequent chunk identifier is misaligned by one, which usually surfaces as a nonsense four-character code rather than a clean failure.</p>
<p>Unknown chunks skip their content and continue. That is what makes the reader tolerant of the many AIFF chunks nobody needs.</p>
<h3>SSND</h3>
<pre><code class="language-smalltalk">parseSSND: aStream size: chunkSize into: info
	self readBigEndian32: aStream.   "offset"
	self readBigEndian32: aStream.   "blockSize"
	info dataOffset: aStream position.
	info dataSize: chunkSize - 8.
	aStream skip: chunkSize - 8
</code></pre>
<p>The header parse records where the audio is and skips over it. Nothing decodes PCM until somebody calls <code>readSamplesFrom:info:</code>. That is what makes opening a crate of files cheap: you get titles and durations without reading a single sample.</p>
<p>The <code>- 8</code> is the offset and blockSize fields, which <code>chunkSize</code> includes and the payload does not.</p>
<h3>The 80-bit sample rate</h3>
<p>COMM stores the sample rate as an IEEE 754 extended precision float: one sign bit, fifteen exponent bits, sixty-four mantissa bits. No Pharo primitive reads these, so both directions are implemented by hand.</p>
<pre><code class="language-smalltalk">result := mantissa asFloat * (2.0 raisedTo: exponent - 16383 - 63)
</code></pre>
<p>16383 is the exponent bias. The 63 is because the mantissa is stored with an explicit integer bit rather than the hidden bit of the more familiar formats, so it represents a value in 1 to 2 scaled by 2^63.</p>
<p>Verified exact for 8000, 22050, 44100, 48000, 88200, 96000, 176400 and 192000, round-tripped through <code>DJAudioFileGenerator &gt;&gt; writeExtended:to:</code>.</p>
<p><strong>It answers a Float, not an Integer.</strong> <code>info sampleRate</code> from an AIFF is <code>48000.0</code>. Equality against <code>48000</code> still holds, so the tests pass, but anything doing exact arithmetic downstream inherits floating point. <code>DJOnsetEnvelope</code> computes <code>frameRate := aSampleRate / hopSize</code> and documents that as an exact Fraction, which is only true when the sample rate arrived as an Integer. Send <code>asInteger</code> at the parse boundary if that matters to you.</p>
<h3>Text chunks</h3>
<p><code>readText:size:</code> strips embedded nulls and trims. AIFF text chunks are not null-terminated by spec, but plenty of writers pad them anyway.</p>
<hr>
<h2>DJAudioThumbnail</h2>
<p>A downsampled peak summary, mirroring JUCE's <code>AudioThumbnail</code>. One min/max <code>Point</code> per block of <code>samplesPerThumbSample</code> source samples, default 512.</p>
<p>The point of it is that zoom is cheap. Peaks are computed once at fine resolution, then re-aggregated per view by <code>peaksForColumns:</code>, never recomputed from source. Drawing cost depends on pixel width, not track length.</p>
<pre><code class="language-smalltalk">peaksForColumns: nColumns
</code></pre>
<p>Answers <code>nColumns</code> pairs, or all the peaks when asked for more columns than it has. <code>DJWaveformElement</code> calls this on every resize and zoom.</p>
<p>Simplifications against JUCE: synchronous, no async level source or change broadcasting, no int8 quantisation, no cache serialisation, mono only. Add the async parts back if large-file loading blocks the UI.</p>
<hr>
<h2>Test generators</h2>
<p><code>DJAudioFileGenerator</code> writes structurally valid files so the readers can be tested against known values without shipping binary fixtures. Three seconds, 24 bit, 48 kHz, mono.</p>
<pre><code class="language-smalltalk">DJAiffGenerator generateTo: FileLocator temp / 'test.aiff'
</code></pre>
<p>Silence by default. Set <code>frequency:</code> for a full-scale sine:</p>
<pre><code class="language-smalltalk">gen := DJAiffGenerator new.
gen frequency: 480.    "480 @ 48000 gives whole cycles"
</code></pre>
<p>Pick a divisor of the sample rate or the last cycle is truncated and the final peak reads low.</p>
<p>The generators are the reason <code>DJAiffAudioFormatTest</code> can assert exact values: it reads back a file whose every field it wrote itself.</p>
<hr>
<h2>Known issues</h2>
<p>Things visible in the current source that will bite someone.</p>
<p><strong><code>readInfoFromFile:</code> is broken.</strong> The method body references <code>formats</code>, which resolves to the instance variable of that name, not the method. The variable is never assigned, so this fails with a nil doesNotUnderstand. Every working call site uses <code>DJAudioFormat new formats detect: ...</code> instead. Either delete the <code>formats</code> instance variable and let the method be found, or lazily initialise it.</p>
<p><strong><code>DJAudioThumbnail</code> subclasses <code>BlElement</code>.</strong> Its own class comment says it is Bloc-free and headless-testable, and the rest of the design depends on that. The superclass should be <code>Object</code>.</p>
<p><strong><code>DJAiffAudioFormat &gt;&gt; readInfoFrom:</code> calls <code>self inform:</code> on a parse error.</strong> That opens a modal dialog from inside a format reader. In a forked analysis job it will block on a UI the caller never asked for. Signal or answer nil silently.</p>
<p><strong>Repeated ANNO chunks overwrite each other.</strong> <code>parseChunk:</code> writes every ANNO to <code>metadata at: 'comment'</code>, so the last one wins. <code>DJAiffGenerator</code> writes four (comment, album, year, genre) and <code>testAiffComment</code> asserts the value is <code>'Genre: Ambient'</code>, which is the last one written. Album, year and genre are silently lost. Collect them into an <code>OrderedCollection</code>, or parse the <code>Key: value</code> convention the generator is already using.</p>
<p><strong><code>DJTrackModel &gt;&gt; genre</code> sends <code>genre</code> to a <code>DJAudioFileInfo</code>,</strong> which has no such method. Guaranteed doesNotUnderstand whenever a track has metadata. <code>DJTrackModel &gt;&gt; fileInfp</code> is also a typo for <code>fileInfo</code>.</p>
<p><strong><code>DJAiffGenerator</code> carries dead parsing methods.</strong> <code>readFormHeaderFrom:</code> and <code>readNextChunkFrom:into:</code> are copy-paste leftovers from the reader. They send <code>readFourCC:</code> and <code>readBigEndian32:</code>, which no generator implements, and <code>parseChunk:size:from:into:</code>, which does not exist on that hierarchy. Delete them.</p>
<p><strong>No float PCM support.</strong> <code>usesFloatingPoint</code> is parsed and ignored.</p>
<hr>
<h2>Adding a format</h2>
<ol>
<li>Subclass <code>DJAudioFormat</code>.</li>
<li>Implement <code>fileExtensions</code> (with leading dots), <code>formatName</code>, and <code>readInfoFrom:</code> answering a <code>DJAudioFileInfo</code> or nil.</li>
<li>Set <code>dataOffset</code> and <code>dataSize</code> during the header parse so sample reading can seek.</li>
<li>Implement <code>readSampleFrom:bytes:</code> for your byte order. The shared <code>readSamplesFrom:info:</code> handles mixdown and normalisation.</li>
<li>Add an instance to <code>DJAudioFormat &gt;&gt; formats</code>.</li>
<li>Write a generator subclass and assert the round trip.</li>
</ol>
<p>Step 3 is the one people skip. Without it the header reads fine and sample loading answers an empty array.</p></body></html>
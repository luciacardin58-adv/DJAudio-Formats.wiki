Welcome to the DJAudio-Formats wiki!
<html><head></head><body><h1>Tempo Estimation</h1>
<p>How PharoDJApp works out the BPM of an audio file.</p>
<p>Two classes, both in <code>DJAudio-Formats</code> under the <code>Analysis</code> tag, both Bloc-free and testable headless:</p>

Class | Input | Output
-- | -- | --
DJOnsetEnvelope | mono Float32Array | onset strength per hop
DJTempoEstimator | an envelope | bpm, phase


<p>Worst case across the full grid: 0.04 BPM. Typical: under 0.001.</p>
<hr>
<h2>Testing</h2>
<p><strong>Synthetic click trains only.</strong> Real music cannot validate an estimator because you have no ground truth to compare against. A click train at a known tempo can.</p>
<p><code>DJTestSignals class &gt;&gt; clickTrainAt:seconds:rate:</code> writes decaying 64-sample bursts at a fixed period.</p>
<p>One subtlety: the true tempo is not the nominal BPM. The period is rounded to whole samples, so</p>
<pre><code>true = rate * 60 / (rate * 60 / bpm) rounded
</code></pre>
<p>At 128 BPM and 44.1 kHz the period is 20672 samples and the true tempo is 127.9992. Do not chase that last hundredth.</p>
<p>The suite keeps one 240 second fixture. It is slow, around 10.6 million samples, and it is the only test that can catch the drift bug, which was completely invisible at the 20 second length everything else uses. One is enough; a second buys nothing.</p>
<p>Regression tests are named for the defect they lock in:</p>
<ul>
<li><code>testLongTrackDoesNotDrift</code></li>
<li><code>testFastTempoIsNotHalved</code></li>
<li><code>testPhaseNormalisedWhenTrackStartsOnBeat</code></li>
</ul>
<hr>
<h2>Limitations</h2>
<p><strong>One constant tempo for the whole track.</strong> Live drumming, rubato, and tracks that change tempo partway all come out wrong.</p>
<p><strong>Percussive onsets assumed.</strong> Ambient material with no transients has no envelope to work with.</p>
<p><strong>No beat grid.</strong> We answer a tempo and a first beat, not a position for every beat, and no downbeat. Rekordbox stores per-beat entries with a bar position of 1 to 4, which needs a different class of algorithm: dynamic programming or an HMM over beat positions, tracking tempo as it moves rather than assuming it does not.</p>
<p>For a verifiable reference implementation of that harder problem, read Mixxx, which is GPL and uses Queen Mary's <code>qm-dsp</code>. <code>DetectionFunction</code> and <code>TempoTrackV2</code> are the two classes worth your time.</p>
<p><strong>Ship a manual override.</strong> Tap tempo or an editable BPM field. Every DJ application has one, and everything above is the reason.</p>
<hr>
<h2>API</h2>
<pre><code class="language-smalltalk">DJOnsetEnvelope class &gt;&gt; on: samples rate: aSampleRate
DJOnsetEnvelope &gt;&gt; frames        "Array of onset strengths, &gt;= 0"
DJOnsetEnvelope &gt;&gt; frameRate     "frames per second, a Fraction"
DJOnsetEnvelope &gt;&gt; hopSize:      "set before computing; default 512"

DJTempoEstimator class &gt;&gt; on: anEnvelope
DJTempoEstimator &gt;&gt; bpm              "Float, or nil if the envelope was too short"
DJTempoEstimator &gt;&gt; phase            "first beat, in frames"
DJTempoEstimator &gt;&gt; phaseInSeconds
DJTempoEstimator &gt;&gt; hasResult
DJTempoEstimator &gt;&gt; minBpm: / maxBpm:   "set before computing; default 60 / 180"
</code></pre>
<p>Results are cached on <code>DJTrackModel</code> by file path. Analysis runs forked, since a five minute track is around 13 million samples, and the deck announces when it lands.</p></body></html>
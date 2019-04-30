<section id="pub-methods">
          <h2><a href="#pub-methods">Public functions</a></h2>
          <dl class="m-doc">
            <dt>
              <span class="m-doc-wrap-bumper">void <a href="#af06b4053de5cc576f69ca63a750e387c" class="m-doc">load</a>(</span><span class="m-doc-wrap">const char* filename,
              const char* units,
              int skip = 2,
              const std::vector&lt;char*&gt;&amp; indicators = std::vector&lt;char*&gt;())</span>
            </dt>
            <dd>Load RV data from a file.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">void <a href="#a20c66870259d099f24c72da41afaabe4" class="m-doc">load_multi</a>(</span><span class="m-doc-wrap">const char* filename,
              const char* units,
              int skip = 2)</span>
            </dt>
            <dd>Load RV data from a multi-instrument file.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">void <a href="#a144374e674c2bd8e33be71c6fc103cee" class="m-doc-self" name="a144374e674c2bd8e33be71c6fc103cee">load_multi</a>(</span><span class="m-doc-wrap">std::vector&lt;char*&gt; filenames,
              const char* units,
              int skip = 2,
              const std::vector&lt;char*&gt;&amp; indicators = std::vector&lt;char*&gt;())</span>
            </dt>
            <dd><span></span></dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a3d57e7972ccf310e19d3b73cac1c2a8c" class="m-doc">N</a>(</span><span class="m-doc-wrap">) const -&gt; int</span>
            </dt>
            <dd>Get the number of RV points.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a1af0aef8fb43b7621e1786c796115dbf" class="m-doc">get_t</a>(</span><span class="m-doc-wrap">) const -&gt; const std::vector&lt;double&gt;&amp;</span>
            </dt>
            <dd>Get the array of times.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a471f388a61e83d75562144eef939f271" class="m-doc">get_y</a>(</span><span class="m-doc-wrap">) const -&gt; const std::vector&lt;double&gt;&amp;</span>
            </dt>
            <dd>Get the array of RVs.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a1411121f21454afd60638512a0e710ae" class="m-doc">get_sig</a>(</span><span class="m-doc-wrap">) const -&gt; const std::vector&lt;double&gt;&amp;</span>
            </dt>
            <dd>Get the array of errors.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a03b4b02cefe1da07a7b41a43dec8ffc9" class="m-doc">get_t_min</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the mininum (starting) time.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a8a224199ec282fe8bf103e048ebd70b8" class="m-doc">get_t_max</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the maximum (ending) time.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a1bc70a060f952349caaf6bb8ae192dab" class="m-doc">get_t_middle</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the middle (average) time.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a0de5e92c9a3f69c88504b8bddca6f863" class="m-doc">get_timespan</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the timespan.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a1bdc3c45d7e9ab4f5c9a00b2269ce9c6" class="m-doc">get_y_min</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the mininum RV.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a0dc45f75fd723e17a9c750a970b4ab88" class="m-doc">get_y_max</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the maximum RV.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#abf70b56a44966fc48b499e8d4d366a9a" class="m-doc">get_RV_span</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the RV span.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a68d741cd0404274a16e75d4853829b4a" class="m-doc">get_RV_var</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the variance of the RVs.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#aa6ac7d942614402d076cb52243d974d3" class="m-doc">get_RV_std</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the standard deviation of the RVs.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#aa51c76cf10d180ab15c7a1e9655df6f7" class="m-doc">get_adjusted_RV_span</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the RV span, adjusted for multiple instruments.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a6dea6afffeb76777010f39f64de1f658" class="m-doc">get_adjusted_RV_var</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the RV variance, adjusted for multiple instruments.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#ad4facba47ee80f387f8dba1b08c21af8" class="m-doc">get_adjusted_RV_std</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the RV standard deviation, adjusted for multiple instruments.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a7b26525a8b8ebbcdf89f7287bcdafd80" class="m-doc">topslope</a>(</span><span class="m-doc-wrap">) const -&gt; double</span>
            </dt>
            <dd>Get the maximum slope allowed by the data.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a31fe8720dd12397babca5ee9db33606e" class="m-doc">get_actind</a>(</span><span class="m-doc-wrap">) const -&gt; const std::vector&lt;std::vector&lt;double&gt;&gt;&amp;</span>
            </dt>
            <dd>Get the array of activity indictators.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a8b7e1081ff43936e72d0521c5f917772" class="m-doc">get_obsi</a>(</span><span class="m-doc-wrap">) const -&gt; const std::vector&lt;int&gt;&amp;</span>
            </dt>
            <dd>Get the array of instrument identifiers.</dd>
            <dt>
              <span class="m-doc-wrap-bumper">auto <a href="#a84f42e58ba88797c0944b5620fd28e38" class="m-doc">Ninstruments</a>(</span><span class="m-doc-wrap">) const -&gt; int</span>
            </dt>
            <dd>Get the number of instruments.</dd>
          </dl>
        </section>
<!DOCTYPE html>

<html lang="en" data-content_root="./">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" /><meta name="generator" content="Docutils 0.19: https://docutils.sourceforge.io/" />
  
  
  <meta name="viewport" content="width=device-width, initial-scale=0.9, maximum-scale=0.9" />

  </head><body>
            
  <section id="module-histogram">
<span id="histogram-module"></span><h1>histogram module</h1>
<dl class="simple">
<dt>dependencies:</dt><dd><p>numpy 1.17.3
scipy 1.4.1</p>
</dd>
<dt>author:</dt><dd><p>Sophia Flury 2022.06.07</p>
</dd>
</dl>
<dl class="py function">
<h2><dt class="sig sig-object py" id="histogram.bernoulli_rvs"></h2>
<span class="sig-prename descclassname"><span class="pre">histogram.</span></span><span class="sig-name descname"><span class="pre">bernoulli_rvs</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">p</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n_samp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">10000</span></span></em><span class="sig-paren">)</span><a class="reference internal" href="_modules/histogram.html#bernoulli_rvs"><span class="viewcode-link"><span class="pre">[source]</span></span></a></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>bernoulli_rvs</p>
</dd>
<dt>Purpose:</dt><dd><p>Sample Bernoulli random variates of a given shape for a given probability of
success.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">p (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>probability of success from the Bernoulli trial</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n_samp (<em>int</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of Bernoulli trials</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">rvs_b (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>1D array containing <cite>n_samp</cite> random samples of  
Bernoulli trials for success probability <cite>p</cite></p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<h2><dt class="sig sig-object py" id="histogram.binom_gehrels"></h2>
<span class="sig-prename descclassname"><span class="pre">histogram.</span></span><span class="sig-name descname"><span class="pre">binom_gehrels</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">n1</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em><span class="sig-paren">)</span><a class="reference internal" href="_modules/histogram.html#binom_gehrels"><span class="viewcode-link"><span class="pre">[source]</span></span></a></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>binom_gehrels</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the binomial confidence intervals for a binomial distribution for
counts n1 that are some fraction p1 of a total number of counts n=n1+n2
such that p1 = n1/n. Solves Gehrels (1986) eqns 16 and 17 for lower and
upper limits on p1 (p_l and p_u, respectively) by root-finding.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n1 (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>number of counts of subset of n</p>
</dd>
<dt class="field-even">n (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>total counts</p>
</dd>
<dt class="field-odd">p_conf (<em>float</em> or <em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>two-sided probability intervals for which
to compute confidence intervals</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf_l (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>lower confidences on p1=n1/n corresponding to p_conf</p>
</dd>
<dt class="field-even">conf_u (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>upper confidences on p1=n1/n corresponding to p_conf</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<h2><dt class="sig sig-object py" id="histogram.calc_uniform_bins"></h2>
<span class="sig-prename descclassname"><span class="pre">histogram.</span></span><span class="sig-name descname"><span class="pre">calc_uniform_bins</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bin_conf</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.95</span></span></em><span class="sig-paren">)</span><a class="reference internal" href="_modules/histogram.html#calc_uniform_bins"><span class="viewcode-link"><span class="pre">[source]</span></span></a></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>calc_uniform_bins</p>
</dd>
<dt>Purpose:</dt><dd><p>Determine the edges for bins which are uniformly populated at confidence
interval specified according to the normal cumulative distribution function.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>array of measurements</p>
</dd>
</dl>
</dd>
<dt>Keyword Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>confidence interval for probit function, default is 0.95.</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">bins (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>the bin edges</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<h2><dt class="sig sig-object py" id="histogram.frac_dist"></h2>
<span class="sig-prename descclassname"><span class="pre">histogram.</span></span><span class="sig-name descname"><span class="pre">frac_dist</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">inds</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">x_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bins</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bin_conf</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">0.99999</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">n_samp</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">10000</span></span></em><span class="sig-paren">)</span><a class="reference internal" href="_modules/histogram.html#frac_dist"><span class="viewcode-link"><span class="pre">[source]</span></span></a></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>frac_dist</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the fraction p1 of measurements x which satisfy some criterion and
determine 1-sigma confidence limits following Gehrels (1986).</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>array of measurements</p>
</dd>
<dt class="field-even">ind (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>array of indices or booleans which select a subset of
x by some specified criterion</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">p1 (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>the fraction of x subset in each bin</p>
</dd>
<dt class="field-even">center (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>the expected center of each bin from the
expected value of each x within the bin range</p>
</dd>
<dt class="field-odd">p1_lower (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>the lower uncertainty in p1</p>
</dd>
<dt class="field-even">p1_upper (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>the upper uncertainty in p1</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<h2><dt class="sig sig-object py" id="histogram.hist_error"></h2>
<span class="sig-prename descclassname"><span class="pre">histogram.</span></span><span class="sig-name descname"><span class="pre">hist_error</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">x</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">x_err</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">bins</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">None</span></span></em><span class="sig-paren">)</span><a class="reference internal" href="_modules/histogram.html#hist_error"><span class="viewcode-link"><span class="pre">[source]</span></span></a></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>hist_error</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the “true” histogram with uncertainties given a set of measurements,
their uncertainties, and bins.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">x (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>array of measurements</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">cts (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>the “counts” of x in each bin</p>
</dd>
<dt class="field-even">center (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>the center of each bin</p>
</dd>
<dt class="field-odd">cts_lower (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>the lower uncertainty in cts</p>
</dd>
<dt class="field-even">cts_upper (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>the upper uncertainty in cts</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<h2><dt class="sig sig-object py" id="histogram.poisson_gehrels"></h2>
<span class="sig-prename descclassname"><span class="pre">histogram.</span></span><span class="sig-name descname"><span class="pre">poisson_gehrels</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">n</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">p_conf</span></span></em><span class="sig-paren">)</span><a class="reference internal" href="_modules/histogram.html#poisson_gehrels"><span class="viewcode-link"><span class="pre">[source]</span></span></a></dt>
<dd><dl class="simple">
<dt>Name:</dt><dd><p>poisson_gehrels</p>
</dd>
<dt>Purpose:</dt><dd><p>Compute the poisson confidence intervals for counts n. Solves Gehrels (1986)
eqns 1 and 2 for lower and upper limits on n (p_l and p_u, respectively) by
root-finding.</p>
</dd>
<dt>Arguments:</dt><dd><dl class="field-list simple">
<dt class="field-odd">n (<em>float</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>total counts</p>
</dd>
<dt class="field-even">p_conf (<em>float</em> or <em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>two-sided probability intervals for which
to compute confidence intervals</p>
</dd>
</dl>
</dd>
<dt>Returns:</dt><dd><dl class="field-list simple">
<dt class="field-odd">conf_l (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-odd"><p>lower confidences on p1=n1/n corresponding to p_conf</p>
</dd>
<dt class="field-even">conf_u (<em>np.ndarray</em>)<span class="colon">:</span></dt>
<dd class="field-even"><p>upper confidences on p1=n1/n corresponding to p_conf</p>
</dd>
</dl>
</dd>
</dl>
</dd></dl>

</section>

Navigation
<p class="caption" role="heading"><span class="caption-text">Contents:</span></p>
<ul class="current">
<li class="toctree-l1 current"><a class="current reference internal" href="#">histogram module</a><ul>
<li class="toctree-l2"><a class="reference internal" href="#histogram.bernoulli_rvs"><code class="docutils literal notranslate"><span class="pre">bernoulli_rvs()</span></code></a></li>
<li class="toctree-l2"><a class="reference internal" href="#histogram.binom_gehrels"><code class="docutils literal notranslate"><span class="pre">binom_gehrels()</span></code></a></li>
<li class="toctree-l2"><a class="reference internal" href="#histogram.calc_uniform_bins"><code class="docutils literal notranslate"><span class="pre">calc_uniform_bins()</span></code></a></li>
<li class="toctree-l2"><a class="reference internal" href="#histogram.frac_dist"><code class="docutils literal notranslate"><span class="pre">frac_dist()</span></code></a></li>
<li class="toctree-l2"><a class="reference internal" href="#histogram.hist_error"><code class="docutils literal notranslate"><span class="pre">hist_error()</span></code></a></li>
<li class="toctree-l2"><a class="reference internal" href="#histogram.poisson_gehrels"><code class="docutils literal notranslate"><span class="pre">poisson_gehrels()</span></code></a></li>
</ul>
</li>
</ul>

  </body>
</html>
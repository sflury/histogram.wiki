<!DOCTYPE html>

<html lang="en" data-content_root="../">
<body>

            
  <h1>Source code for histogram</h1><div class="highlight"><pre>
<span></span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">dependencies:</span>
<span class="sd">    numpy 1.17.3</span>
<span class="sd">    scipy 1.4.1</span>

<span class="sd">author:</span>
<span class="sd">    Sophia Flury 2022.06.07</span>
<span class="sd">&#39;&#39;&#39;</span>
<span class="kn">import</span> <span class="nn">numpy</span> <span class="k">as</span> <span class="nn">np</span>
<span class="kn">from</span> <span class="nn">scipy.special</span> <span class="kn">import</span> <span class="n">ndtr</span><span class="p">,</span><span class="n">ndtri</span><span class="p">,</span><span class="n">erf</span><span class="p">,</span><span class="n">gammaincc</span><span class="p">,</span><span class="n">gammaln</span><span class="p">,</span><span class="n">iv</span>
<span class="kn">from</span> <span class="nn">scipy.optimize</span> <span class="kn">import</span> <span class="n">newton</span>

<div class="viewcode-block" id="bernoulli_rvs">
<a class="viewcode-back" href="https://github.com/sflury/histogram/wiki/API#histogram.bernoulli_rvs">[docs]</a>
<span class="k">def</span> <span class="nf">bernoulli_rvs</span><span class="p">(</span><span class="n">p</span><span class="p">,</span><span class="n">n_samp</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="mf">1e4</span><span class="p">)):</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">    Name:</span>
<span class="sd">        bernoulli_rvs</span>

<span class="sd">    Purpose:</span>
<span class="sd">        Sample Bernoulli random variates of a given shape for a given probability of</span>
<span class="sd">        success.</span>

<span class="sd">    Arguments:</span>
<span class="sd">        :p (*float*): probability of success from the Bernoulli trial</span>

<span class="sd">    Keyword Arguments:</span>
<span class="sd">        :n_samp (*int*): number of Bernoulli trials</span>

<span class="sd">    Returns:</span>
<span class="sd">        :rvs_b (*np.ndarray*): 1D array containing `n_samp` random samples of  </span>
<span class="sd">            Bernoulli trials for success probability `p`</span>
<span class="sd">    &#39;&#39;&#39;</span>
    <span class="c1"># sample Bernoulli variates using uniform random variates</span>
    <span class="n">rvs_u</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">random</span><span class="o">.</span><span class="n">uniform</span><span class="p">(</span><span class="n">size</span><span class="o">=</span><span class="n">n_samp</span><span class="p">)</span>
    <span class="c1"># assume no successful trials at first</span>
    <span class="n">rvs_b</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">rvs_u</span><span class="o">.</span><span class="n">shape</span><span class="p">)</span>
    <span class="c1"># if rvs_u &lt; p, then bin trial is successful</span>
    <span class="n">rvs_b</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">rvs_u</span> <span class="o">&lt;</span> <span class="n">p</span><span class="p">)]</span> <span class="o">=</span> <span class="mf">1.</span>
    <span class="k">return</span> <span class="n">rvs_b</span></div>


<div class="viewcode-block" id="poisson_gehrels">
<a class="viewcode-back" href="https://github.com/sflury/histogram/wiki/API#histogram.poisson_gehrels">[docs]</a>
<span class="k">def</span> <span class="nf">poisson_gehrels</span><span class="p">(</span><span class="n">n</span><span class="p">,</span><span class="n">p_conf</span><span class="p">):</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">    Name:</span>
<span class="sd">        poisson_gehrels</span>

<span class="sd">    Purpose:</span>
<span class="sd">        Compute the poisson confidence intervals for counts n. Solves Gehrels (1986)</span>
<span class="sd">        eqns 1 and 2 for lower and upper limits on n (p_l and p_u, respectively) by</span>
<span class="sd">        root-finding.</span>

<span class="sd">    Arguments:</span>
<span class="sd">        :n (*float*): total counts</span>
<span class="sd">        :p_conf (*float* or *np.ndarray*): two-sided probability intervals for which</span>
<span class="sd">                                to compute confidence intervals</span>

<span class="sd">    Returns:</span>
<span class="sd">        :conf_l (*np.ndarray*): lower confidences on p1=n1/n corresponding to p_conf</span>
<span class="sd">        :conf_u (*np.ndarray*): upper confidences on p1=n1/n corresponding to p_conf</span>
<span class="sd">    &#39;&#39;&#39;</span>
    <span class="c1"># check for array</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="nb">hasattr</span><span class="p">(</span><span class="n">p_conf</span><span class="p">,</span><span class="s1">&#39;__len__&#39;</span><span class="p">):</span>
        <span class="n">p_conf</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">p_conf</span><span class="p">])</span>
    <span class="c1"># upper quantiles from two-sided confidence intervals</span>
    <span class="n">q_u</span> <span class="o">=</span> <span class="mf">0.5</span><span class="o">+</span><span class="mf">0.5</span><span class="o">*</span><span class="n">p_conf</span>
    <span class="c1"># starting arrays for lower and upper confidences in p</span>
    <span class="n">conf_l</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">p_conf</span><span class="o">.</span><span class="n">shape</span><span class="p">)</span> <span class="c1"># if n=0, then lower confidence is zero</span>
    <span class="n">conf_u</span> <span class="o">=</span> <span class="mf">1.841</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">ones</span><span class="p">(</span><span class="n">p_conf</span><span class="o">.</span><span class="n">shape</span><span class="p">)</span>  <span class="c1"># if n=0, then upper confidence is 1.841</span>
    <span class="c1"># if n1 = 0, then pl = 0</span>
    <span class="k">if</span> <span class="n">n</span> <span class="o">!=</span> <span class="mi">0</span> <span class="p">:</span>
        <span class="c1"># all counts from 0 to n1-1</span>
        <span class="n">x</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">arange</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="n">n</span><span class="p">,</span><span class="mi">1</span><span class="p">)</span><span class="o">//</span><span class="mi">1</span>
        <span class="c1"># for each interval</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">p_conf</span><span class="p">)):</span>
            <span class="c1"># define function taking difference of confidence limit and</span>
            <span class="c1"># Gehrels (1986) Eqn 2</span>
            <span class="n">func</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">p_l</span><span class="p">:</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">exp</span><span class="p">(</span><span class="n">x</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">log</span><span class="p">(</span><span class="n">p_l</span><span class="p">)</span><span class="o">-</span><span class="p">(</span><span class="n">p_l</span><span class="o">+</span><span class="n">gammaln</span><span class="p">(</span><span class="n">x</span><span class="o">+</span><span class="mi">1</span><span class="p">))))</span><span class="o">-</span><span class="n">q_u</span><span class="p">[</span><span class="n">i</span><span class="p">]</span>
            <span class="c1"># set equal to zero and solve for pl using root-finding</span>
            <span class="n">p_l</span> <span class="o">=</span> <span class="n">newton</span><span class="p">(</span><span class="n">func</span><span class="p">,</span><span class="nb">max</span><span class="p">([</span><span class="n">n</span><span class="o">-</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="n">n</span><span class="p">),</span><span class="mf">0.5</span><span class="p">]),</span><span class="n">tol</span><span class="o">=</span><span class="mi">2</span><span class="o">**-</span><span class="mi">32</span><span class="p">)</span>
            <span class="k">if</span> <span class="n">p_l</span> <span class="o">&gt;</span> <span class="mi">0</span><span class="p">:</span>
                <span class="n">conf_l</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">p_l</span>
    <span class="c1"># all counts from 0 to n1</span>
    <span class="n">x</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">arange</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="n">n</span><span class="o">+</span><span class="mi">1</span><span class="p">,</span><span class="mi">1</span><span class="p">)</span><span class="o">//</span><span class="mi">1</span>
    <span class="c1"># for each interval</span>
    <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">p_conf</span><span class="p">)):</span>
        <span class="c1"># define function taking difference of confidence limit and</span>
        <span class="c1"># Gehrels (1986) Eqn 1</span>
        <span class="n">func</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">p_u</span><span class="p">:</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">exp</span><span class="p">(</span><span class="n">x</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">log</span><span class="p">(</span><span class="n">p_u</span><span class="p">)</span><span class="o">-</span><span class="p">(</span><span class="n">p_u</span><span class="o">+</span><span class="n">gammaln</span><span class="p">(</span><span class="n">x</span><span class="o">+</span><span class="mi">1</span><span class="p">))))</span><span class="o">-</span><span class="mi">1</span><span class="o">+</span><span class="n">q_u</span><span class="p">[</span><span class="n">i</span><span class="p">]</span>
        <span class="c1"># set equal to zero and solve for pl using root-finding</span>
        <span class="n">conf_u</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">newton</span><span class="p">(</span><span class="n">func</span><span class="p">,</span><span class="nb">max</span><span class="p">([</span><span class="n">n</span><span class="o">+</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="n">n</span><span class="p">),</span><span class="mi">2</span><span class="p">]),</span><span class="n">tol</span><span class="o">=</span><span class="mi">2</span><span class="o">**-</span><span class="mi">32</span><span class="p">)</span>
    <span class="k">return</span> <span class="n">conf_l</span><span class="p">,</span><span class="n">conf_u</span></div>


<div class="viewcode-block" id="binom_gehrels">
<a class="viewcode-back" href="https://github.com/sflury/histogram/wiki/API#histogram.binom_gehrels">[docs]</a>
<span class="k">def</span> <span class="nf">binom_gehrels</span><span class="p">(</span><span class="n">n1</span><span class="p">,</span><span class="n">n</span><span class="p">,</span><span class="n">p_conf</span><span class="p">):</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">    Name:</span>
<span class="sd">        binom_gehrels</span>

<span class="sd">    Purpose:</span>
<span class="sd">        Compute the binomial confidence intervals for a binomial distribution for</span>
<span class="sd">        counts n1 that are some fraction p1 of a total number of counts n=n1+n2</span>
<span class="sd">        such that p1 = n1/n. Solves Gehrels (1986) eqns 16 and 17 for lower and</span>
<span class="sd">        upper limits on p1 (p_l and p_u, respectively) by root-finding.</span>

<span class="sd">    Arguments:</span>
<span class="sd">        :n1 (*float*): number of counts of subset of n</span>
<span class="sd">        :n (*float*): total counts</span>
<span class="sd">        :p_conf (*float* or *np.ndarray*): two-sided probability intervals for which</span>
<span class="sd">                                to compute confidence intervals</span>

<span class="sd">    Returns:</span>
<span class="sd">        :conf_l (*np.ndarray*): lower confidences on p1=n1/n corresponding to p_conf</span>
<span class="sd">        :conf_u (*np.ndarray*): upper confidences on p1=n1/n corresponding to p_conf</span>
<span class="sd">    &#39;&#39;&#39;</span>
    <span class="c1"># fraction p1 = n1/(n1+n2)</span>
    <span class="n">p1</span> <span class="o">=</span> <span class="n">n1</span><span class="o">/</span><span class="n">n</span>
    <span class="c1"># check for array</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="nb">hasattr</span><span class="p">(</span><span class="n">p_conf</span><span class="p">,</span><span class="s1">&#39;__len__&#39;</span><span class="p">):</span>
        <span class="n">p_conf</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">p_conf</span><span class="p">])</span>
    <span class="c1"># upper quantiles from confidence intervals</span>
    <span class="n">q_u</span> <span class="o">=</span> <span class="mf">0.5</span><span class="o">+</span><span class="mf">0.5</span><span class="o">*</span><span class="n">p_conf</span>
    <span class="c1"># starting arrays for lower and upper confidences in p</span>
    <span class="n">conf_l</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">p_conf</span><span class="o">.</span><span class="n">shape</span><span class="p">)</span> <span class="c1"># if n1=0, then lower confidence is zero</span>
    <span class="n">conf_u</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">ones</span><span class="p">(</span><span class="n">p_conf</span><span class="o">.</span><span class="n">shape</span><span class="p">)</span>  <span class="c1"># if n1=n, then upper confidence is one</span>
    <span class="c1"># if n1 = 0, then pl = 0</span>
    <span class="k">if</span> <span class="n">n1</span> <span class="o">!=</span> <span class="mi">0</span><span class="p">:</span>
        <span class="c1"># all counts from 0 to n1-1</span>
        <span class="n">x</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">arange</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="n">n1</span><span class="p">,</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># binomial coefficient n choose x = n!/(x!(n-x)!)</span>
        <span class="c1"># and k! = Gamma(k+1), using ln(Gamma) to prevent overflow</span>
        <span class="n">bincoef</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">exp</span><span class="p">(</span><span class="n">gammaln</span><span class="p">(</span><span class="n">n</span><span class="o">+</span><span class="mi">1</span><span class="p">)</span><span class="o">-</span><span class="n">gammaln</span><span class="p">(</span><span class="n">x</span><span class="o">+</span><span class="mi">1</span><span class="p">)</span><span class="o">-</span><span class="n">gammaln</span><span class="p">(</span><span class="n">n</span><span class="o">-</span><span class="n">x</span><span class="o">+</span><span class="mi">1</span><span class="p">))</span>
        <span class="c1"># for each interval</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">p_conf</span><span class="p">)):</span>
            <span class="c1"># define function taking difference of confidence limit and</span>
            <span class="c1"># Gehrels (1986) Eqn 17</span>
            <span class="n">func</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">p_l</span><span class="p">:</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">bincoef</span><span class="o">*</span><span class="n">p_l</span><span class="o">**</span><span class="n">x</span><span class="o">*</span><span class="p">(</span><span class="mi">1</span><span class="o">-</span><span class="n">p_l</span><span class="p">)</span><span class="o">**</span><span class="p">(</span><span class="n">n</span><span class="o">-</span><span class="n">x</span><span class="p">))</span><span class="o">-</span><span class="n">q_u</span><span class="p">[</span><span class="n">i</span><span class="p">]</span>
            <span class="c1"># set equal to zero and solve for pl using root-finding</span>
            <span class="n">p_l</span> <span class="o">=</span> <span class="n">newton</span><span class="p">(</span><span class="n">func</span><span class="p">,</span><span class="n">p1</span><span class="p">,</span><span class="n">tol</span><span class="o">=</span><span class="mi">2</span><span class="o">**-</span><span class="mi">50</span><span class="p">)</span>
            <span class="k">if</span> <span class="n">p_l</span> <span class="o">&gt;</span> <span class="mi">0</span><span class="p">:</span>
                <span class="n">conf_l</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">p_l</span>
    <span class="c1"># if n1 = n, then pu = 1</span>
    <span class="k">if</span> <span class="n">n1</span> <span class="o">!=</span> <span class="n">n</span><span class="p">:</span>
        <span class="c1"># all counts from 0 to n1</span>
        <span class="n">x</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">arange</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="n">n1</span><span class="o">+</span><span class="mi">1</span><span class="p">,</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># binomial coefficient n choose x = n!/(x!(n-x)!)</span>
        <span class="c1"># and k! = Gamma(k+1), using ln(Gamma) to prevent overflow</span>
        <span class="n">bincoef</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">exp</span><span class="p">(</span><span class="n">gammaln</span><span class="p">(</span><span class="n">n</span><span class="o">+</span><span class="mi">1</span><span class="p">)</span><span class="o">-</span><span class="n">gammaln</span><span class="p">(</span><span class="n">x</span><span class="o">+</span><span class="mi">1</span><span class="p">)</span><span class="o">-</span><span class="n">gammaln</span><span class="p">(</span><span class="n">n</span><span class="o">-</span><span class="n">x</span><span class="o">+</span><span class="mi">1</span><span class="p">))</span>
        <span class="c1"># for each interval</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">p_conf</span><span class="p">)):</span>
            <span class="c1"># define function taking difference of confidence limit and</span>
            <span class="c1"># Gehrels (1986) Eqn 16</span>
            <span class="n">func</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">p_u</span><span class="p">:</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">bincoef</span><span class="o">*</span><span class="n">p_u</span><span class="o">**</span><span class="n">x</span><span class="o">*</span><span class="p">(</span><span class="mi">1</span><span class="o">-</span><span class="n">p_u</span><span class="p">)</span><span class="o">**</span><span class="p">(</span><span class="n">n</span><span class="o">-</span><span class="n">x</span><span class="p">))</span><span class="o">-</span><span class="mi">1</span><span class="o">+</span><span class="n">q_u</span><span class="p">[</span><span class="n">i</span><span class="p">]</span>
            <span class="c1"># set equal to zero and solve for pl using root-finding</span>
            <span class="n">p_u</span> <span class="o">=</span> <span class="n">newton</span><span class="p">(</span><span class="n">func</span><span class="p">,</span><span class="n">p1</span><span class="p">,</span><span class="n">tol</span><span class="o">=</span><span class="mi">2</span><span class="o">**-</span><span class="mi">50</span><span class="p">)</span>
            <span class="k">if</span> <span class="n">p_u</span> <span class="o">&lt;</span> <span class="mf">1.</span><span class="p">:</span>
                <span class="n">conf_u</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">p_u</span>
    <span class="k">return</span> <span class="n">conf_l</span><span class="p">,</span><span class="n">conf_u</span></div>


<span class="c1"># function to get error in histogram bin counts</span>
<span class="c1">#</span>
<div class="viewcode-block" id="hist_error">
<a class="viewcode-back" href="https://github.com/sflury/histogram/wiki/API#histogram.hist_error">[docs]</a>
<span class="k">def</span> <span class="nf">hist_error</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">x_err</span><span class="o">=</span><span class="kc">None</span><span class="p">,</span><span class="n">bins</span><span class="o">=</span><span class="kc">None</span><span class="p">):</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">    Name:</span>
<span class="sd">        hist_error</span>

<span class="sd">    Purpose:</span>
<span class="sd">        Compute the &quot;true&quot; histogram with uncertainties given a set of measurements,</span>
<span class="sd">        their uncertainties, and bins.</span>

<span class="sd">    Arguments:</span>
<span class="sd">        :x (*np.ndarray*): array of measurements</span>

<span class="sd">    Returns:</span>
<span class="sd">        :cts (*np.ndarray*): the &quot;counts&quot; of x in each bin</span>
<span class="sd">        :center (*np.ndarray*): the center of each bin</span>
<span class="sd">        :cts_lower (*np.ndarray*): the lower uncertainty in cts</span>
<span class="sd">        :cts_upper (*np.ndarray*): the upper uncertainty in cts</span>
<span class="sd">    &#39;&#39;&#39;</span>
    <span class="c1"># define bins if not provided</span>
    <span class="k">if</span> <span class="n">np</span><span class="o">.</span><span class="n">any</span><span class="p">(</span><span class="n">bins</span> <span class="o">==</span> <span class="kc">None</span><span class="p">):</span>
        <span class="n">bins</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">linspace</span><span class="p">(</span><span class="nb">min</span><span class="p">(</span><span class="n">x</span><span class="p">)</span><span class="o">//</span><span class="mi">1</span><span class="p">,</span><span class="nb">max</span><span class="p">(</span><span class="n">x</span><span class="p">)</span><span class="o">//</span><span class="mi">1</span><span class="o">+</span><span class="mi">1</span><span class="p">,</span><span class="nb">int</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">))))</span>
    <span class="c1"># number of bins</span>
    <span class="n">n_bins</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">bins</span><span class="p">)</span><span class="o">-</span><span class="mi">1</span><span class="p">)</span>
    <span class="c1"># Poisson binomial method if errors provided</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="n">np</span><span class="o">.</span><span class="n">any</span><span class="p">(</span><span class="n">x_err</span> <span class="o">==</span> <span class="kc">None</span><span class="p">):</span>
        <span class="c1"># normal PMF for variable mean and standard deviation</span>
        <span class="n">pmf</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">x</span><span class="p">,</span><span class="n">mu</span><span class="p">,</span><span class="n">sig</span><span class="p">:</span> <span class="n">np</span><span class="o">.</span><span class="n">exp</span><span class="p">(</span><span class="o">-</span><span class="mf">0.5</span><span class="o">*</span><span class="p">((</span><span class="n">x</span><span class="o">-</span><span class="n">mu</span><span class="p">)</span><span class="o">/</span><span class="n">sig</span><span class="p">)</span><span class="o">**</span><span class="mi">2</span><span class="p">)</span><span class="o">/</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span>
        <span class="n">pmf_ij</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">pmf</span><span class="p">(</span><span class="n">bin_i</span><span class="p">,</span><span class="n">x</span><span class="p">,</span><span class="n">x_err</span><span class="p">)</span> <span class="k">for</span> <span class="n">bin_i</span> <span class="ow">in</span> <span class="n">bins</span><span class="p">])</span>
        <span class="c1"># normal CDF for variable mean and standard deviation</span>
        <span class="n">cdf</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">x</span><span class="p">,</span><span class="n">mu</span><span class="p">,</span><span class="n">sig</span><span class="p">:</span> <span class="mf">0.5</span><span class="o">+</span><span class="mf">0.5</span><span class="o">*</span><span class="n">erf</span><span class="p">((</span><span class="n">x</span><span class="o">-</span><span class="n">mu</span><span class="p">)</span><span class="o">/</span><span class="p">(</span><span class="nb">abs</span><span class="p">(</span><span class="n">sig</span><span class="p">)</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="p">)))</span>
        <span class="c1"># array of probabilities p_ij that jth measurement x landed in ith bin</span>
        <span class="c1"># given the ith bin limits [b_i-1,b_i] and the uncertainty s_j in x_j</span>
        <span class="c1"># following P(b_i-1 &lt; x_j &lt; b_i) = cdf(x_j|b_i,s_j) - cdf(x_j|b_i-1,s_j)</span>
        <span class="n">cdf_ij</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">cdf</span><span class="p">(</span><span class="n">bin_i</span><span class="p">,</span><span class="n">x</span><span class="p">,</span><span class="n">x_err</span><span class="p">)</span> <span class="k">for</span> <span class="n">bin_i</span> <span class="ow">in</span> <span class="n">bins</span><span class="p">])</span>
        <span class="n">prb_ij</span> <span class="o">=</span> <span class="n">cdf_ij</span><span class="p">[</span><span class="mi">1</span><span class="p">:]</span><span class="o">-</span><span class="n">cdf_ij</span><span class="p">[:</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span>
        <span class="c1"># array of bin edge expected values</span>
        <span class="c1"># from integral u * pmf(u|x,x_err) du from -inf to bin_edge</span>
        <span class="n">cent_ij</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span><span class="o">*</span><span class="n">x</span><span class="o">*</span><span class="n">cdf_ij</span><span class="p">[</span><span class="n">i</span><span class="p">]</span><span class="o">-</span><span class="n">x_err</span><span class="o">*</span><span class="n">pmf_ij</span><span class="p">[</span><span class="n">i</span><span class="p">]</span>\
                            <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_bins</span><span class="o">+</span><span class="mi">1</span><span class="p">)])</span><span class="o">/</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span>
        <span class="c1"># bin center is integral u * pmf(u|x,x_err) du from bin_low to bin_up,</span>
        <span class="c1"># i.e., difference of bin edge expected values, normalized by bin counts</span>
        <span class="n">cent</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">cent_ij</span><span class="p">[</span><span class="mi">1</span><span class="p">:]</span><span class="o">-</span><span class="n">cent_ij</span><span class="p">[:</span><span class="o">-</span><span class="mi">1</span><span class="p">],</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span><span class="o">/</span><span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">prb_ij</span><span class="p">,</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># check for iffy values</span>
        <span class="n">prb_ij</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">prb_ij</span><span class="o">&lt;</span><span class="mi">0</span><span class="p">)]</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="n">prb_ij</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">prb_ij</span><span class="o">&gt;</span><span class="mi">1</span><span class="p">)]</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="n">prb_ij</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">isnan</span><span class="p">(</span><span class="n">prb_ij</span><span class="p">))]</span> <span class="o">=</span> <span class="mf">0.5</span>
        <span class="c1"># mean counts is sum of probabilities</span>
        <span class="n">counts</span> <span class="o">=</span> <span class="n">prb_ij</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># variance is sum of p*(1-p)</span>
        <span class="n">var</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">prb_ij</span><span class="o">*</span><span class="p">(</span><span class="mi">1</span><span class="o">-</span><span class="n">prb_ij</span><span class="p">),</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="n">p_lo</span> <span class="o">=</span> <span class="n">counts</span><span class="o">-</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="n">var</span><span class="p">)</span>
        <span class="n">p_up</span> <span class="o">=</span> <span class="n">counts</span><span class="o">+</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="n">var</span><span class="p">)</span>
    <span class="c1"># Gehrels (1986) method if no errors provided</span>
    <span class="k">else</span><span class="p">:</span>
        <span class="c1"># histogram</span>
        <span class="n">counts</span><span class="p">,</span><span class="n">bins</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">nanhistogram</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">bins</span><span class="o">=</span><span class="n">bins</span><span class="p">)</span>
        <span class="c1"># bin centers</span>
        <span class="n">cent</span> <span class="o">=</span> <span class="p">(</span><span class="n">bins</span><span class="p">[:</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span><span class="o">+</span><span class="n">bins</span><span class="p">[</span><span class="mi">1</span><span class="p">:])</span><span class="o">/</span><span class="mf">2.</span>
        <span class="c1"># confidences</span>
        <span class="n">p_lo</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">n_bins</span><span class="p">)</span>
        <span class="n">p_up</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">n_bins</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_bins</span><span class="p">):</span>
            <span class="n">p_lo</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="n">p_up</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">poisson_gehrels</span><span class="p">(</span><span class="n">counts</span><span class="p">[</span><span class="n">i</span><span class="p">]</span><span class="o">//</span><span class="mi">1</span><span class="p">,</span><span class="mf">0.68268949</span><span class="p">)</span>
    <span class="c1"># return</span>
    <span class="k">return</span> <span class="n">counts</span><span class="p">,</span><span class="n">cent</span><span class="p">,</span><span class="n">counts</span><span class="o">-</span><span class="n">p_lo</span><span class="p">,</span><span class="n">p_up</span><span class="o">-</span><span class="n">counts</span></div>


<div class="viewcode-block" id="calc_uniform_bins">
<a class="viewcode-back" href="https://github.com/sflury/histogram/wiki/API#histogram.calc_uniform_bins">[docs]</a>
<span class="k">def</span> <span class="nf">calc_uniform_bins</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">bin_conf</span><span class="o">=</span><span class="mf">0.95</span><span class="p">):</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">    Name:</span>
<span class="sd">        calc_uniform_bins</span>

<span class="sd">    Purpose:</span>
<span class="sd">        Determine the edges for bins which are uniformly populated at confidence</span>
<span class="sd">        interval specified according to the normal cumulative distribution function.</span>

<span class="sd">    Arguments:</span>
<span class="sd">        :x (*np.ndarray*): array of measurements</span>

<span class="sd">    Keyword Arguments:</span>
<span class="sd">        :conf (*float*): confidence interval for probit function, default is 0.95.</span>

<span class="sd">    Returns:</span>
<span class="sd">        :bins (*np.ndarray*): the bin edges</span>
<span class="sd">    &#39;&#39;&#39;</span>
    <span class="c1"># optimal number of uniformly populated bins</span>
    <span class="n">n_bins</span> <span class="o">=</span> <span class="nb">int</span><span class="p">((</span><span class="mi">2</span><span class="o">*</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="nb">float</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">))</span><span class="o">**</span><span class="mi">2</span><span class="o">/</span><span class="n">ndtri</span><span class="p">(</span><span class="n">bin_conf</span><span class="p">))</span><span class="o">**</span><span class="mf">0.2</span><span class="p">)</span><span class="o">//</span><span class="mi">1</span><span class="o">+</span><span class="mi">1</span><span class="p">)</span>
    <span class="c1"># number of measurements per bin</span>
    <span class="n">n_vals</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">)</span><span class="o">/</span><span class="n">n_bins</span><span class="p">)</span>
    <span class="c1"># rank-ordered measurements</span>
    <span class="n">x_sort</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">sort</span><span class="p">(</span><span class="n">x</span><span class="p">)</span>
    <span class="c1"># array of bin edges</span>
    <span class="n">bins</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">n_bins</span><span class="p">)</span>
    <span class="c1"># intermediate bin edges are between n_vals*i and n_vals*i+1</span>
    <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">1</span><span class="p">,</span><span class="n">n_bins</span><span class="p">):</span>
        <span class="k">if</span> <span class="n">n_vals</span><span class="o">*</span><span class="n">i</span> <span class="o">&lt;</span> <span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">)</span> <span class="p">:</span>
            <span class="n">bins</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="p">(</span><span class="n">x_sort</span><span class="p">[</span><span class="n">n_vals</span><span class="o">*</span><span class="n">i</span><span class="p">]</span><span class="o">+</span><span class="n">x_sort</span><span class="p">[</span><span class="n">n_vals</span><span class="o">*</span><span class="n">i</span><span class="o">+</span><span class="mi">1</span><span class="p">])</span><span class="o">/</span><span class="mf">2.</span>
    <span class="c1"># upper limit is highest xvalue</span>
    <span class="n">bins</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span> <span class="o">=</span> <span class="n">x_sort</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span>
    <span class="c1"># adjust lower and upper limits based on range of data set</span>
    <span class="n">bins</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span> <span class="o">=</span> <span class="n">x_sort</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span><span class="o">-</span><span class="nb">abs</span><span class="p">(</span><span class="n">x_sort</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span><span class="o">-</span><span class="n">x_sort</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
    <span class="n">bins</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span> <span class="o">=</span> <span class="n">x_sort</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span><span class="o">+</span><span class="nb">abs</span><span class="p">(</span><span class="n">x_sort</span><span class="p">[</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span><span class="o">-</span><span class="n">x_sort</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
    <span class="k">return</span> <span class="n">bins</span></div>


<div class="viewcode-block" id="frac_dist">
<a class="viewcode-back" href="https://github.com/sflury/histogram/wiki/API#histogram.frac_dist">[docs]</a>
<span class="k">def</span> <span class="nf">frac_dist</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">inds</span><span class="p">,</span><span class="n">x_err</span><span class="o">=</span><span class="kc">None</span><span class="p">,</span><span class="n">bins</span><span class="o">=</span><span class="kc">None</span><span class="p">,</span><span class="n">bin_conf</span><span class="o">=</span><span class="mf">0.99999</span><span class="p">,</span><span class="n">n_samp</span><span class="o">=</span><span class="mi">10000</span><span class="p">):</span>
<span class="w">    </span><span class="sd">&#39;&#39;&#39;</span>
<span class="sd">    Name:</span>
<span class="sd">        frac_dist</span>

<span class="sd">    Purpose:</span>
<span class="sd">        Compute the fraction p1 of measurements x which satisfy some criterion and</span>
<span class="sd">        determine 1-sigma confidence limits following Gehrels (1986).</span>

<span class="sd">    Arguments:</span>
<span class="sd">        :x (*np.ndarray*): array of measurements</span>
<span class="sd">        :ind (*np.ndarray*): array of indices or booleans which select a subset of</span>
<span class="sd">                            x by some specified criterion</span>

<span class="sd">    Returns:</span>
<span class="sd">        :p1 (*np.ndarray*): the fraction of x subset in each bin</span>
<span class="sd">        :center (*np.ndarray*): the expected center of each bin from the</span>
<span class="sd">                            expected value of each x within the bin range</span>
<span class="sd">        :p1_lower (*np.ndarray*): the lower uncertainty in p1</span>
<span class="sd">        :p1_upper (*np.ndarray*): the upper uncertainty in p1</span>
<span class="sd">    &#39;&#39;&#39;</span>
    <span class="c1"># calculate number of bins</span>
    <span class="k">if</span> <span class="n">np</span><span class="o">.</span><span class="n">any</span><span class="p">(</span><span class="n">bins</span> <span class="o">==</span> <span class="kc">None</span><span class="p">):</span>
        <span class="n">bins</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">)))</span><span class="o">-</span><span class="mi">1</span>
    <span class="c1"># number of bins</span>
    <span class="k">if</span> <span class="nb">hasattr</span><span class="p">(</span><span class="n">bins</span><span class="p">,</span><span class="s1">&#39;__len__&#39;</span><span class="p">):</span>
        <span class="n">n_bins</span> <span class="o">=</span> <span class="nb">len</span><span class="p">(</span><span class="n">bins</span><span class="p">)</span><span class="o">-</span><span class="mi">1</span>
    <span class="k">else</span><span class="p">:</span>
        <span class="n">n_bins</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">copy</span><span class="p">(</span><span class="n">bins</span><span class="p">)</span>
    <span class="c1"># histograms</span>
    <span class="n">thist</span><span class="p">,</span><span class="n">bins</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">nanhistogram</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">bins</span><span class="o">=</span><span class="n">bins</span><span class="p">)</span>
    <span class="n">shist</span><span class="p">,</span><span class="n">bins</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">nanhistogram</span><span class="p">(</span><span class="n">x</span><span class="p">[</span><span class="n">inds</span><span class="p">],</span><span class="n">bins</span><span class="o">=</span><span class="n">bins</span><span class="p">)</span>
    <span class="c1"># bin centers</span>
    <span class="n">cent</span> <span class="o">=</span> <span class="p">(</span><span class="n">bins</span><span class="p">[:</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span><span class="o">+</span><span class="n">bins</span><span class="p">[</span><span class="mi">1</span><span class="p">:])</span><span class="o">/</span><span class="mf">2.</span>
    <span class="c1"># if x uncertainties provided, do an MC simulation of Bernoulli trials</span>
    <span class="k">if</span> <span class="ow">not</span> <span class="n">np</span><span class="o">.</span><span class="n">any</span><span class="p">(</span><span class="n">x_err</span> <span class="o">==</span> <span class="kc">None</span><span class="p">):</span>
        <span class="c1"># normal PMF for variable mean and standard deviation</span>
        <span class="n">pmf</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">x</span><span class="p">,</span><span class="n">mu</span><span class="p">,</span><span class="n">sig</span><span class="p">:</span> <span class="n">np</span><span class="o">.</span><span class="n">exp</span><span class="p">(</span><span class="o">-</span><span class="mf">0.5</span><span class="o">*</span><span class="p">((</span><span class="n">x</span><span class="o">-</span><span class="n">mu</span><span class="p">)</span><span class="o">/</span><span class="n">sig</span><span class="p">)</span><span class="o">**</span><span class="mi">2</span><span class="p">)</span><span class="o">/</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span>
        <span class="n">pmf_ij</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">pmf</span><span class="p">(</span><span class="n">bin_i</span><span class="p">,</span><span class="n">x</span><span class="p">,</span><span class="n">x_err</span><span class="p">)</span> <span class="k">for</span> <span class="n">bin_i</span> <span class="ow">in</span> <span class="n">bins</span><span class="p">])</span>
        <span class="c1"># normal CDF for variable mean and standard deviation</span>
        <span class="n">cdf</span> <span class="o">=</span> <span class="k">lambda</span> <span class="n">x</span><span class="p">,</span><span class="n">mu</span><span class="p">,</span><span class="n">sig</span><span class="p">:</span> <span class="mf">0.5</span><span class="o">+</span><span class="mf">0.5</span><span class="o">*</span><span class="n">erf</span><span class="p">((</span><span class="n">x</span><span class="o">-</span><span class="n">mu</span><span class="p">)</span><span class="o">/</span><span class="p">(</span><span class="nb">abs</span><span class="p">(</span><span class="n">sig</span><span class="p">)</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="p">)))</span>
        <span class="n">cdf_ij</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">cdf</span><span class="p">(</span><span class="n">bin_i</span><span class="p">,</span><span class="n">x</span><span class="p">,</span><span class="n">x_err</span><span class="p">)</span> <span class="k">for</span> <span class="n">bin_i</span> <span class="ow">in</span> <span class="n">bins</span><span class="p">])</span>
        <span class="c1"># array of probabilities p_ij that jth measurement x landed in ith bin</span>
        <span class="c1"># given the ith bin limits [b_i-1,b_i] and the uncertainty s_j in x_j</span>
        <span class="c1"># following P(b_i-1 &lt; x_j &lt; b_i) = cdf(x_j|b_i,s_j) - cdf(x_j|b_i-1,s_j)</span>
        <span class="n">prb_ij</span> <span class="o">=</span> <span class="n">cdf_ij</span><span class="p">[</span><span class="mi">1</span><span class="p">:]</span><span class="o">-</span><span class="n">cdf_ij</span><span class="p">[:</span><span class="o">-</span><span class="mi">1</span><span class="p">]</span>
        <span class="c1"># array of bin centers</span>
        <span class="c1"># from integral u * pmf(u|x,x_err) du from -inf to bin_edge</span>
        <span class="n">cent_ij</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">array</span><span class="p">([</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span><span class="o">*</span><span class="n">x</span><span class="o">*</span><span class="n">cdf_ij</span><span class="p">[</span><span class="n">i</span><span class="p">]</span><span class="o">-</span><span class="n">x_err</span><span class="o">*</span><span class="n">pmf_ij</span><span class="p">[</span><span class="n">i</span><span class="p">]</span>\
                            <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_bins</span><span class="o">+</span><span class="mi">1</span><span class="p">)])</span><span class="o">/</span><span class="n">np</span><span class="o">.</span><span class="n">sqrt</span><span class="p">(</span><span class="mi">2</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span>
        <span class="n">cent</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">cent_ij</span><span class="p">[</span><span class="mi">1</span><span class="p">:]</span><span class="o">-</span><span class="n">cent_ij</span><span class="p">[:</span><span class="o">-</span><span class="mi">1</span><span class="p">],</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span><span class="o">/</span><span class="n">np</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">prb_ij</span><span class="p">,</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># check for iffy values</span>
        <span class="n">prb_ij</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">prb_ij</span><span class="o">&lt;</span><span class="mi">0</span><span class="p">)]</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="n">prb_ij</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">prb_ij</span><span class="o">&gt;</span><span class="mi">1</span><span class="p">)]</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="n">prb_ij</span><span class="p">[</span><span class="n">np</span><span class="o">.</span><span class="n">where</span><span class="p">(</span><span class="n">np</span><span class="o">.</span><span class="n">isnan</span><span class="p">(</span><span class="n">prb_ij</span><span class="p">))]</span> <span class="o">=</span> <span class="mf">0.5</span>
        <span class="c1"># mean counts is sum of probabilities, so use sums to get ratio</span>
        <span class="n">p1</span> <span class="o">=</span> <span class="n">prb_ij</span><span class="p">[:,</span><span class="n">inds</span><span class="p">]</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span><span class="o">/</span><span class="n">prb_ij</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># MC simulation to get uncertainties</span>
        <span class="n">rvs</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">((</span><span class="n">n_bins</span><span class="p">,</span><span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">),</span><span class="mi">10000</span><span class="p">))</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_bins</span><span class="p">):</span>
            <span class="k">for</span> <span class="n">j</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">x</span><span class="p">)):</span>
                <span class="c1"># sample Bernoulli random variates</span>
                <span class="n">rvs</span><span class="p">[</span><span class="n">i</span><span class="p">,</span><span class="n">j</span><span class="p">]</span> <span class="o">=</span> <span class="n">bernoulli_rvs</span><span class="p">(</span><span class="n">prb_ij</span><span class="p">[</span><span class="n">i</span><span class="p">,</span><span class="n">j</span><span class="p">],</span><span class="n">n_samp</span><span class="o">=</span><span class="nb">len</span><span class="p">(</span><span class="n">rvs</span><span class="p">[</span><span class="n">i</span><span class="p">,</span><span class="n">j</span><span class="p">]))</span>
        <span class="c1"># ratio of subset successes to total successes from variates</span>
        <span class="n">p1_samp</span> <span class="o">=</span> <span class="n">rvs</span><span class="p">[:,</span><span class="n">inds</span><span class="p">]</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span><span class="o">/</span><span class="n">rvs</span><span class="o">.</span><span class="n">sum</span><span class="p">(</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># use quantiles to get confidence limits</span>
        <span class="n">p_lo</span><span class="p">,</span><span class="n">p_up</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">quantile</span><span class="p">(</span><span class="n">p1_samp</span><span class="p">,[</span><span class="mf">0.1587</span><span class="p">,</span><span class="mf">0.8413</span><span class="p">],</span><span class="n">axis</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="c1"># in case of nans, revert to Gehrels (1986) for upper limits</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_bins</span><span class="p">):</span>
            <span class="k">if</span> <span class="n">p_lo</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">&lt;=</span> <span class="mf">0.01</span> <span class="ow">or</span> <span class="ow">not</span> <span class="n">np</span><span class="o">.</span><span class="n">isfinite</span><span class="p">(</span><span class="n">p_lo</span><span class="p">[</span><span class="n">i</span><span class="p">]):</span>
                <span class="n">p_lo</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">binom_gehrels</span><span class="p">(</span><span class="n">shist</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="n">thist</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="mf">0.68268949</span><span class="p">)[</span><span class="mi">0</span><span class="p">]</span>
            <span class="k">if</span> <span class="n">p_up</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">&gt;=</span> <span class="mf">0.99</span> <span class="ow">or</span> <span class="ow">not</span> <span class="n">np</span><span class="o">.</span><span class="n">isfinite</span><span class="p">(</span><span class="n">p_up</span><span class="p">[</span><span class="n">i</span><span class="p">]):</span>
                <span class="n">p_up</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">binom_gehrels</span><span class="p">(</span><span class="n">shist</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="n">thist</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="mf">0.68268949</span><span class="p">)[</span><span class="mi">1</span><span class="p">]</span>
    <span class="c1"># if no uncertainties, use Gehrels (1986)</span>
    <span class="k">else</span><span class="p">:</span>
        <span class="c1"># confidences</span>
        <span class="n">p_lo</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">n_bins</span><span class="p">)</span>
        <span class="n">p_up</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">zeros</span><span class="p">(</span><span class="n">n_bins</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">n_bins</span><span class="p">):</span>
            <span class="n">p_lo</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="n">p_up</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">binom_gehrels</span><span class="p">(</span><span class="n">shist</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="n">thist</span><span class="p">[</span><span class="n">i</span><span class="p">],</span><span class="mf">0.68268949</span><span class="p">)</span>
        <span class="n">p1</span> <span class="o">=</span> <span class="n">shist</span><span class="o">/</span><span class="n">thist</span>
    <span class="c1"># return to user</span>
    <span class="k">return</span> <span class="n">p1</span><span class="p">,</span><span class="n">cent</span><span class="p">,</span><span class="n">p1</span><span class="o">-</span><span class="n">p_lo</span><span class="p">,</span><span class="n">p_up</span><span class="o">-</span><span class="n">p1</span></div>


  </body>
</html>
Welcome to the LiPS wiki!

Group formed by Khang Pham, Molly McLain and Sebastián Gómez studying the 7-Lithium cosmological abundance problem.

# **Introduction**

The cosmological lithium problem has been studied by nuclear astrophysicists for decades yet still remains unsolved. The problem is that Big Bang Nucleosynthesis (BBN) theory predicts a <sup>7</sup>Li abundance which is about 3 times higher than what it actually observed.  During BBN, <sup>7</sup>Li is effectively destroyed through <sup>7</sup>Li(p,alpha)<sup>4</sup>He, such that the majority of the remaining <sup>7</sup>Li is produced indirectly via the decay of <sup>7</sup>Be. Therefore, constraining the reaction rates for the <sup>7</sup>Be production and destruction is essential for understanding the <sup>7</sup>Li problem. In particular, the destruction reaction <sup>7</sup>Be(d,p)<sup>8</sup>Be is poorly constrained by experimental data and could potentially have a very large impact on <sup>7</sup>Li production. The goal of this project is to use FRESCO to gain insight into the <sup>7</sup>Be(d,p)<sup>8</sup>Be reaction, particularly for the 16.626 MeV state, in the context of the lithium problem. We plan to use FRESCO to calculate the DWBA cross sections for <sup>7</sup>Be(d,p)<sup>8</sup>Be to the 16.626 MeV state. With these and with the experimental cross sections, we can calculate the spectroscopic factors, C<sup>2</sup>S:

$`\left(\frac{d\sigma}{d\Omega}\right)_{exp}=C^2S\left(\frac{d\sigma}{d\Omega}\right)_{DWBA}`$

These spectroscopic factors can then be used to calculate the partial widths:

$`\Gamma_a=C^2S\Gamma_{sp}`$

The reaction rate can then be calculated using these partial widths with e.g., the Breit-Wigner formula:

$`N_A<\sigma v>_r = 1.540\times10^{11}(\mu T_9)^{-\frac{3}{2}}\omega\gamma_r e^{(-\frac{11.605E_r}{T_9})}`$

$`\omega\gamma_r=\frac{2J_r+1}{(2J_1+1)(2J_2+1)}\frac{\Gamma_a\Gamma_b}{\Gamma_{tot}}`$

# **Method**
To ensure that we were running FRESCO correctly, we found a paper that studied the <sup>7</sup>Li(d,p)<sup>8</sup>Li reaction (DOI 10.1140/epja/i2017-12361-y) both experimentally and with FRESCO calculations. We used the Koning-Delaroche (K-D) potential parameters given in this paper and were able to replicate the angular distributions for both elastic scattering (<sup>7</sup>Li(d,d)<sup>7</sup>Li) and for the <sup>7</sup>Li(d,p)<sup>8</sup>Li reaction to the ground state. These are shown below: 
![](https://github.com/IReNA-NucAstro-QuestionsTools/LiPS/blob/f73d307a950e0230c8f7d425af5ee22d3640640b/7Li_elastic_paper.png)]
![](https://github.com/IReNA-NucAstro-QuestionsTools/LiPS/blob/cfcebcf77b0d5bb7969da9b690c8e82fec50f895/7Li%20Elastic%20Scattering.png)


Once we successfully replicated the angular distributions produced by FRESCO for <sup>7</sup>Li(d,p)<sup>8</sup>Li, we were able to move on to our reaction of interest, the <sup>7</sup>Be(d,p)<sup>8</sup>Be. 
  


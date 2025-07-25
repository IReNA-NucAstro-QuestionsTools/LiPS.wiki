Welcome to the LiPS wiki!

Group formed by Khang Pham, Molly McLain, and Sebastián Gómez studying the 7-Lithium cosmological abundance problem.
# **Overview**
Neutron-induced charged-particle emission reactions, specifically (n,α) and (n,p), play a critical role in nuclear astrophysics, particularly in scenarios like Big Bang Nucleosynthesis (BBN). However, direct measurements of these reactions on short-lived or unstable nuclei such as <sup>7</sup>Be remain experimentally challenging. To overcome this, surrogate methods using one-neutron transfer reactions, such as the <sup>7</sup>Be(d,p) reaction, are employed to indirectly probe these neutron-induced reactions. In this work, we utilize the reaction code FRESCO to perform Distorted-Wave Born Approximation (DWBA) calculations, systematically testing various nuclear potentials to reproduce experimental differential cross sections. By identifying the optimal potentials that closely match experimental data, we extract accurate spectroscopic factors, ultimately enabling a reliable determination of the astrophysical significant <sup>7</sup>Be(n,α) and <sup>7</sup>Be(n,p) reaction rates. 

# **Introduction**

The cosmological lithium problem has been studied by nuclear astrophysicists for decades, yet remains unsolved. The problem arises because Big Bang Nucleosynthesis (BBN) theory predicts a <sup>7</sup>Li abundance which is about 3 times higher than what is observed, as shown here. ![](https://github.com/IReNA-NucAstro-QuestionsTools/LiPS/blob/2a793561847af7e48295889b4e0bd910eed52c2e/Liproblem.png)  
During BBN, <sup>7</sup>Li is effectively destroyed by the reaction <sup>7</sup>Li(p,α)<sup>4</sup>He, meaning the majority of the remaining <sup>7</sup>Li is produced indirectly via the decay of <sup>7</sup>Be. Therefore, constraining the reaction rates governing the production and destruction of <sup>7</sup>Be is essential for understanding the <sup>7</sup>Li discrepancy, particularly through the reactions <sup>7</sup>Be(n,p)<sup>7</sup>Li and <sup>7</sup>Be(d,p)<sup>8</sup>Be. Specifically, the destruction reaction <sup>7</sup>Be(d,p)<sup>8</sup>Be is poorly constrained experimentally and could significantly impact the <sup>7</sup>Li abundance.

The destruction reaction may proceed through intermediate states in <sup>8</sup>Be by <sup>7</sup>Be(d,p)<sup>8</sup>Be*, or in a 3-particle decay of <sup>9</sup>B. The reaction rates for this are highly uncertain (~factor of 10) due to the uncertainty of the resonance energy around 16.8 MeV. In this context, no data extracting contributions of excited states around 16 MeV exist in the <sup>7</sup>Be+d channel. The 16.8 MeV state of <sup>9</sup>B may decay by proton emission to a highly excited state in <sup>8</sup>Be at 16.626 MeV, subsequently breaking into two α particles. To determine fully the contribution of the <sup>7</sup>Be(d,p)<sup>8</sup>Be reaction to the <sup>7</sup>Li abundance, it needs to be measured for <sup>8</sup>Be excitations around 16 MeV [1,2].

The goal of this project is to use FRESCO to gain insight into the <sup>7</sup>Be(d,p)<sup>8</sup>Be reaction, particularly for the 16.626 MeV state, in the context of the lithium problem. We plan to use FRESCO to calculate the DWBA cross sections for <sup>7</sup>Be(d,p)<sup>8</sup>Be to the 16.626 MeV state. With these and with the experimental cross sections, we can calculate the spectroscopic factors, C<sup>2</sup>S:

$`\left(\frac{d\sigma}{d\Omega}\right)_{exp}=C^2S\left(\frac{d\sigma}{d\Omega}\right)_{DWBA}`$

These spectroscopic factors can then be used to calculate the partial widths:

$`\Gamma_a=C^2S\Gamma_{sp}`$

The reaction rate can then be calculated using these partial widths with e.g., the Breit-Wigner formula:

$`N_A<\sigma v>_r = 1.540\times10^{11}(\mu T_9)^{-\frac{3}{2}}\omega\gamma_r e^{(-\frac{11.605E_r}{T_9})}`$

$`\omega\gamma_r=\frac{2J_r+1}{(2J_1+1)(2J_2+1)}\frac{\Gamma_a\Gamma_b}{\Gamma_{tot}}`$

# **Method**
To confirm that we were correctly running FRESCO, we identified a paper ([3]) that studied the <sup>7</sup>Li(d,p)<sup>8</sup>Li reaction both experimentally and with FRESCO calculations. However, the angular distributions we obtained were not identical to those published, primarily because the original paper did not specify binding energy potentials. We therefore selected our own binding potential parameters. We used the Koning-Delaroche (K-D) potential parameters given in this paper and were able to replicate the angular distributions for both elastic scattering (<sup>7</sup>Li(d,d)<sup>7</sup>Li) and for the <sup>7</sup>Li(d,p)<sup>8</sup>Li reaction to the ground state. These results are shown below:
![](https://github.com/IReNA-NucAstro-QuestionsTools/LiPS/blob/edec741c18a3375fd12c2ea76248294f49dabaa3/7Li_elastic_comp_updated.png)

Once we successfully replicated the angular distributions produced by FRESCO for <sup>7</sup>Li(d,p)<sup>8</sup>Li, we were able to proceed to our reaction of interest, <sup>7</sup>Be(d,p)<sup>8</sup>Be. Using the potential parameters given in [1], we successfully reproduced the elastic scattering angular distributions and the angular distributions for the 16.626 MeV state in <sup>7</sup>Li(d,p)<sup>8</sup>Be. After exploring several variations of the potential parameters, we achieved improved agreement with the experimental data for both the elastic scattering and the (d,p) reaction for the ground states and first 3 excited states, as illustrated below:
![](https://github.com/IReNA-NucAstro-QuestionsTools/LiPS/blob/e1cd30e870a5f3667e9739973488b5f8b8ba28a3/8Be_comp_updated_again.png)

# **Conclusion**
In summary, we have performed FRESCO calculations for the <sup>7</sup>Be(d,p)<sup>8</sup>Be reaction populating the astrophysically significant 16.626 MeV state. By systematically varying the potential parameters, we calculated cross sections that match the experimental data more closely than the previous calculations presented in [1]. Though there may still be improvements needed, our calculated angular distributions, spectroscopic factors can now be extracted, partial widths calculated, and subsequently used to better constrain the <sup>7</sup>Be(d,p)<sup>8</sup>Be reaction rate. Ultimately, these calculations could provide better insights into the lithium problem.

# **References**
1. https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.128.252701
2. https://journals.aps.org/prl/pdf/10.1103/PhysRevLett.122.182701
3. https://link.springer.com/article/10.1140/epja/i2017-12361-y


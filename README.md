# Generative-and-Kernel-Methods  
*Prof. Purushottam Kar*

**Objective**  
- Designed and analyzed ML systems for generative classification, kernel regression, and hardware security  

**Approach**  
- Implemented GMM based generative classifiers on MNIST, varying mixture components K from 1 to 20  
- Evaluated classification and reconstruction accuracy under structured missing pixel corruption on MNIST  
- Designed custom polynomial kernels, tuning degree and coef0 to maximize R² on 1000 test samples  
- Inverted 1089 dimensional XOR Arbiter PUF linear models to recover 256 non negative delay parameters  

**Impact**  
- Achieved 6–9% accuracy improvement over single Gaussian baselines as mixture components increased  
- Reconstructed hardware models with low error while enforcing non-negativity on 256 delays  

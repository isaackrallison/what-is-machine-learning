# Supervised Learning Lab

An interactive study guide for §1.1–1.2 of Kevin P. Murphy, *Probabilistic Machine Learning: An Introduction*
(what machine learning is, then supervised learning: classification on the Iris data, empirical risk minimization, uncertainty and maximum likelihood, regression, overfitting and generalization, and the no free lunch theorem).

**Live:** https://isaackrallison.github.io/what-is-machine-learning/

Every section has an **Explain it** box at four levels (Kid, High school, Undergrad, Grad / MLE), switchable globally from the top bar.

- **1.1 What is machine learning?** Mitchell's T, E and P on the Iris data: a nearest-centroid learner's test accuracy as the number of training flowers grows (a learning curve averaged over 60 random training sets), plus its probability distribution over species for any test flower you click.
- **1.2 Supervised learning:** all 150 rows of the Iris design matrix (Table 1.1's rows marked). Untick features to change D, click a row to see x_n and y_n, and compare the shape of Iris's matrix with tall (housing, MNIST) and wide (gene expression) datasets.
- **1.2.1–1.2.1.1 Classification:** label random flowers drawn to scale from their four measurements and get scored with the misclassification rate; an image-size calculator for D = C × D₁ × D₂.
- **1.2.1.2 Exploratory data analysis:** Figure 1.3's pair plot with class KDEs on the diagonal. Click a panel to enlarge it, hide classes, and plant three mislabeled flowers and a typo to find by eye.
- **1.2.1.3 Learning a classifier:** Figure 1.4. Drag the petal-length and petal-width thresholds and watch the decision regions, the tree's node counts and the training errors; depth-1 mode is Eq. 1.1; search every split pair.
- **1.2.1.4 Empirical risk minimization:** edit the loss matrix (zero-one or Table 1.2's poisonous Virginica) and watch the empirical risk curve over the second threshold, its argmin (Eq. 1.6) and the confusion matrix times the loss.
- **1.2.1.5 Uncertainty:** the softmax by hand (Eq. 1.8, with the shift invariance), then a 3-class logistic regression on the petals: click anywhere for logits, probabilities and the expected loss of each guess under Table 1.2.
- **1.2.1.6 Maximum likelihood:** binary logistic regression (Versicolor vs Virginica). Drag (w, b) on the NLL contour map or step gradient descent to the MLE; per-flower −log p bars.
- **1.2.2 Regression:** Figure 1.5's data with a draggable line and Gaussian noise curves. Check NLL = MSE/(2σ²) + const live (Eq. 1.21), compare ℓ₂ and ℓ₁ fits, and add an outlier.
- **1.2.2.1 Linear regression:** residuals and their literal squares (Figure 1.5b) linked to a draggable point on the MSE bowl over (w, b); animate to the least squares solution.
- **1.2.2.2 Polynomial regression:** degrees 1–20 on 21 points (Figure 1.7a–c) with φ(x) under the cursor, and a rotatable 3-D version of Figure 1.6: linear plane vs quadratic (Eq. 1.27) on synthetic room temperatures.
- **1.2.2.3 Deep neural networks:** a 1- or 2-hidden-layer tanh network trained live with Adam; watch the learned features φ(x; V) move, next to fixed polynomial features.
- **1.2.3 Overfitting and generalization:** Figure 1.7d's train and test MSE vs degree plus the exact population risk, the generalization gap, an inset fit for any degree, adjustable N, and a validation set for honest model selection.
- **1.2.4 No free lunch:** brute force over all 256 Boolean functions on 3 bits shows every learner averages exactly 50% on unseen inputs; restricting to smooth or parity-like worlds picks different winners. Then three worlds × three models with a different winner in each row.
- A 51-question quiz tagged by level and a cheat sheet.

Single self-contained `index.html`, no build step. Loads Google Fonts and MathJax from cdnjs. The Iris data (Fisher 1936) are embedded; all other data are synthetic and generated in the page from fixed seeds. Every fit (QR least squares, softmax regression, Newton and gradient descent, IRLS for ℓ₁, Adam for the network) and the NFL enumeration are computed live in the browser.

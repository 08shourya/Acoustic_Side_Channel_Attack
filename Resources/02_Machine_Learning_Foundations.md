# Meeting 2 · Machine learning foundations

[Project overview](../README.md) · [Previous lesson](01_Audio_Processing.md)

## Homework before the next meeting

Study **softmax** and **cross-entropy loss**. Be ready to explain how a classifier’s raw scores (logits) become probabilities and how the probability assigned to the correct class affects the loss.

### Why confidence matters

Two classifiers both predict the wrong class. One assigns the correct class a probability of 40%, the other just 1%. Accuracy counts both predictions as errors. How does cross-entropy distinguish them?

For logits $z$ and a single correct class $y$, softmax gives the probability of class $i$, and cross-entropy measures the loss for that example.

$$
p_i = \frac{e^{z_i}}{\sum_j e^{z_j}}, \qquad L = -\ln p_y
$$

| Probability assigned to the correct class | Cross-entropy loss |
| ---: | ---: |
| 40% | 0.92 |
| 1% | 4.61 |

The second classifier assigns much less probability to the correct answer, so it incurs a larger loss.

### Study resources

- [Cross-entropy loss, first explanation](https://www.youtube.com/watch?v=GlYgs6v2YfU&t=384s)
- [Cross-entropy loss, second explanation](https://www.youtube.com/watch?v=KHVR587oW8I&t=833s)
- [Softmax function](https://www.youtube.com/watch?v=oJU6-qW6xZU)

![Meeting 2 homework illustration](https://hackmd.io/_uploads/Hy59Tlvb7e.png)

## Lecture review

| Topic | Visual explanations |
| --- | --- |
| Gradient descent | [First video](https://www.youtube.com/watch?v=IHZwWFHWa-w&t=739s) · [Second video](https://www.youtube.com/watch?v=sDv4f4s2SB8&t=85s) |
| K-nearest neighbours (KNN) | [Three-minute overview](https://www.youtube.com/watch?v=gs9E7E0qOIc&t=1s) |
| Support vector machines (SVMs) | [Two-minute overview](https://www.youtube.com/watch?v=_YPScrckx28&t=2s) |

## Optional mathematical background

For a detailed derivation, watch [Andrew Ng’s Stanford CS229 lecture on support vector machines](https://www.youtube.com/watch?v=lDwow4aOrtg). The [complete CS229 playlist](https://www.youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU) covers the broader mathematical foundations of machine learning.

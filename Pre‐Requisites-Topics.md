# Normalizing Flows
The name “normalizing flow” can be interpreted as the following:
1. “**Normalizing**” means that the change of variables gives a normalized density after applying an invertible transformation.
2. “**Flow**” means that the invertible transformations can be composed with each other to create more complex invertible transformations.

In normalizing flows, we wish to map simple distributions (easy to sample and evaluate densities) to complex ones (learned via data).

## sample
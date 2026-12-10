
# Hydrogen-Visualizer-WebVersion

This is the Web-Version of a project I completed together with a small group for a coding competition at ETH Zürich. Full discolsure: This web adaptation was made using generative AI, so if you would like to look at what we actually coded, take a look here: [Original Hydrogen Visualizer](https://github.com/TheWolphen/Hydrogen-Visualizer)

The aim of this web-version is to supply an easy to access, free and intuitive simulator of Hydrogen Orbitals.

<p align="center">
  <img src="./preview.png.png" alt="Hydrogen Orbital Visualizer" width="700">
</p>

## Motivation

Because there is no other simulator of this quality online, it is a great tool for teaching in school and in universities to familiarize students with the idea of probability densities. It is also great for checking your intuition for how an orbital should look against how it really does, which is particularly nice if you are learning the mathematical theory of Quantum Mechanics. The pictures you can render with this simulator are also useful for solid state physics, because you can approximate many atoms as hydrogen atoms, with different Bohr Radii and Rydberg Energies.

## Technicalities

## How to use

The simulator offers a good variety of functionality - the following table explains all the features (from the top of the page to the bottom);

| Feature | Purpose |
|------------|---------|
| Quantum state controls    | Input Principal, Orbital and Magnetic quantum numbers. Controls the Eigenstate of your atom.     |
| Generate orbital      | Calculates orbital based on given parameters. Orbital will not update if you do not press this!|
| Particle controls      | Particle count adjust number of particles, marker diameter sets relative size of particles, colouring can be deactivated |
| Probability current      | Enable animation of particles and set speed on a logarithmic scale |
| Visualization      | Enable bloom effect and set its intensity. Set clipping planes to see inside the orbital |

## The Physics

### Underlying Physics

#### Atomic Units

Important to note for reading the code in the original repository, is that we used the convention of Atomic units. This is improtant because most equations change, but they are all correct, because we can choose that;

```math
\hbar=m_e=e=4\pi\varepsilon_0=1.
```

And our unit of length becomes;

```math
a_0
=
\frac{4\pi\varepsilon_0\hbar^2}{m_e e^2}
\approx 5.292\times10^{-11}\,\mathrm{m}.
```

And energy;

```math
E_h
=
\frac{\hbar^2}{m_ea_0^2}
\approx 27.2114\,\mathrm{eV}.
```

And time;

```math
t_a
=
\frac{\hbar}{E_h}
\approx 2.419\times10^{-17}\,\mathrm{s}.
```

If you do the math, the hydrogen Hamiltonian simplifies to

```math
\hat{H}
=
-\frac{1}{2}\nabla^2-\frac{1}{r}.
```

Viola! We lose the pesky units which are terrible to code, and get something quite a bit nicer.

#### The Hydrogen Atom

Here for a short overview of the formulae we used to compute the probability distributions.

The totalwavefunction can be separated into radial and angular wavefunctions;

```math
\boxed{
\psi_{nlm}(r,\theta,\phi)
=
R_{nl}(r)Y_l^m(\theta,\phi)
}
```

Here, $R_{nl}$ is the radial wavefunction, while $Y_l^m$ is a spherical harmonic.

##### Radial Wavefunction

```math
R_{nl}(r)
=
\sqrt{
\left(\frac{2}{na_0}\right)^3
\frac{(n-l-1)!}{2n(n+l)!}
}
e^{-\xi/2}
\xi^l
L_{n-l-1}^{2l+1}(\xi),
```

where

```math
\xi=\frac{2r}{na_0}
```

and $L_k^\alpha$ corresponds to a generalized Laguerre polynomial, so that;

```math
L_k^\alpha(x)
=
\sum_{j=0}^{k}
(-1)^j
\binom{k+\alpha}{k-j}
\frac{x^j}{j!}.
```

##### Spherical Harmonics

Normalized;

```math
Y_l^m(\theta,\phi)
=
\sqrt{
\frac{2l+1}{4\pi}
\frac{(l-m)!}{(l+m)!}
}
P_l^m(\cos\theta)e^{im\phi},
```

where $P_l^m$ is an associated Legendre function, defined as;

```math
P_l^m(x)
=
(-1)^m
(1-x^2)^{m/2}
\frac{d^m}{dx^m}P_l(x),
```

with the Legendre polynomials given by Rodrigues formula;

```math
P_l(x)
=
\frac{1}{2^ll!}
\frac{d^l}{dx^l}(x^2-1)^l.
```

#### Quantum Mechanical Probability Current

The probability current can be described by the following equation, and coloquially can be referred to as "expected velocity", though there are a few problems with that term. However, it does behave as we would expect the velocity of a hypotheical semi-classical electron would; the further away from the ucleus the slower it gets. For no angular momentum, it is simply zero.

```math
\boxed{
\frac{\partial\rho}{\partial t}
+
\nabla\cdot\mathbf{j}
=
0.
}
```

In atomic units, this simplifies to

```math
\mathbf{j}
=
\operatorname{Im}
\left(
\Psi^*\nabla\Psi
\right).
```

The velocity field around our atom becomes;

```math
\boxed{
\mathbf{v}
=
\frac{m\hbar}{m_e r\sin\theta}
\hat{\boldsymbol{\phi}}.
}
```

With cylindrical coordinates, we get;

```math
v_\phi
=
\frac{m\hbar}{m_e r_\perp}.
```

For opposite magnetic quantum numbers,

```math
\mathbf{j}_{nl,-m}
=
-\mathbf{j}_{nlm}.
```

Which can be seen nicely in our animation as well.

The relationship between tangential velocity and angular velocity is

```math
v_\phi=r_\perp\omega_\phi.
```

Substituting, we get as our final expression for the animated velocities;

With

```math
r_\perp^2=x^2+y^2,
```

We get:

```math
\boxed{
\omega_\phi
=
\frac{m}{x^2+y^2}.
}
```

Because of these properties, we can calculate the particle positions directly from elapsed simulation time - which saved a lot of rendering and GPU resources. One thing worth noting is that the atomic unit for time is excruciatingly small, so we added a multiplier to make it more pedagogical (and understandable).

### Physical Interpretation and Limitations

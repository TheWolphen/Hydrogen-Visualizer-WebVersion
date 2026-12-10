# Hydrogen-Visualizer-WebVersion
This is the Web-Version of a project I completed together with a small group for a coding competition at ETH Zürich. Full discolsure: This web adaptation was made using generative AI, so if you would like to look at what we actually coded, take a look here: [(https://github.com/TheWolphen/Hydrogen-Visualizer)] 

The aim of this web-version is to supply an easy to access, free and intuitive simulator of Hydrogen Orbitals. 

![Hydrogen Orbital Visualizer](assets/Screenshot 2026-12-10 204334.png)

##Motivation

Because there is no other simulator of this quality online, it is a great tool for teaching in school and in universities to familiarize students with the idea of probability densities. It is also great for checking your intuition for how an orbital should look against how it really does, which is particularly nice if you are learning the mathematical theory of Quantum Mechanics. The pictures you can render with this simulator are also useful for solid state physics, because you can approximate many atoms as hydrogen atoms, with different Bohr Radii and Rydberg Energies.

##Technicalities
#How to use
The simulator offers a good variety of functionality - the following table explains all the features (from the top of the page to the bottom;

| Feature | Purpose |
|------------|---------|
| Quantum state controls    | Input Principal, Orbital and Magnetic quantum numbers. Controls the Eigenstate of your atom.     |
| Generate orbital      | Calculates orbital based on given parameters. Orbital will not update if you do not press this!|
| Particle controls      | Particle count adjust number of particles, marker diameter sets relative size of particles, colouring can be deactivated |
| Probability current      | Enable animation of particles and set speed on a logarithmic scale |
| Visualization      | Enable bloom effect and set its intensity. Set clipping planes to see inside the orbital |

#The Physics

# Overview of the _sPyns_ architecture

## Contents

* [Terminology](#terminology)

## Terminology

I am employing the [C4 Model](https://c4model.com/) diagram approach to plan out the _sPyns_ architecture. Definitions for the different types of diagrams used in this approach are provided below,

* **Context diagram** - Context diagrams provide a high-level overview of how the software system fits into the scope of the world around it.

* **Container diagram** - Container diagrams "zoom in" on the different system boxes in the context diagram and model the system architecture as a series of connected containers. Each container is an independent unit that operates independently from the other containers. Communication between containers is handled using message-passing protocols.

* **Component diagram** - Component diagrams zoom in on an individual container, showing the components inside it. This summarizes the major structural building blocks of the container and their interactions.
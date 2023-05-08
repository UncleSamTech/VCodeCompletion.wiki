# Papers Related to OBJ-IR Found on ICLC 

## Live Coding Through Rule-Based Modelling of High-Level Structures: exploring output spaces of algorithmic composition systems(http://dx.doi.org/10.5281/zenodo.19326)

**Abstract**

Live coding commonly takes pieces of code from algorithmic composition systems. However, sometimes algorithmic generators either do not consistently show high-level properties, like dramatic transition among parts, or simply, our aesthetic criterion prefers some particular cases among all the possible. In such cases, it is useful to have tools for exploring the output space of generative systems, in order to identify and categorize outputs with specific properties. This paper presents an approach to creating linguistic rules out of human-evaluated patterns and their potential uses in live coding to create high-level structures. The methodology starts with a set of sampled examples from an algorithmic system that is evaluated by the user through qualitative linguistic variables. Then, the examples along with the user's evaluation are analyzed through an inductive and rule extraction methodology. For a particular example case, these rules are extracted and evaluated. Its application then as information used for writing code on the fly, as well as its implementation in the form of filters or generators is presented.

***

## Approximate Programming(http://dx.doi.org/10.5281/zenodo.19340)

**Abstract**

Approximate programming is a novel approach to live coding that augments traditional programming methods with methods of generating and editing code through real-time numerical processes, using an underlying system that employs representations and transformations from gene expression programming. It aims to provide a hybrid environment where code can be created and modified expressively with multiparametric controllers, as well as with conventional text editing tools. It does this while aiming to keep the code as the central point of representation in the system. Two case studies are presented where the system has been used in live performances for musical improvisation and then for generative audio visualization. Initial trials of the system highlight its strengths as an embodied method for the control of complex code structures and as a novel method for combining low-level conceptual structures into higher-level forms. The case studies show two key limitations of the system, with challenges in comprehension of the final code output in text form, and difficulties arising from the highly nonlinear nature of the input-output mappings. Initials solutions are presented in the form of a GUI system for interacting with code in tree representation form.


***

## Encoding Data into Sound and Music: A Live-Coding Approach (https://www.semanticscholar.org/paper/Encoding-Data-into-Sound-and-Music-%3A-A-Live-Coding-Tsuchiya-Freeman/9937bc9a8cdf6c1106610f0e81bcfabd3a027247)

**Abstract**

This study proposes the use of external data in live-coding performance as a mechanism to achieve constraint- or theme-driven creativity. It discusses the analysis of data structures and transforming them to various musical structures while addressing common issues such as the choice of data-processing techniques in time-critical context, handling of previously unseen data, aesthetic presentation of data, and comprehension of data through sound


***

## CodeBank: Exploring public and private working environments in collaborative live coding performance (https://www.semanticscholar.org/paper/CodeBank%3A-Exploring-public-and-private-working-in-Kirkbride/84b905ae73fb0c10a4b137751a3f106b60908a1b)

**Abstract**

This paper introduces the collaborative live coding platform, CodeBank, which utilizes public and private working within
musical performances across a network. CodeBank allows live coders to create polished live performances of improvised
and experimental music using the live coding environment, FoxDot. The system is split into two applications; client and
server. The server application generates audio for the audience while performers use the client to listen to and experiment
with, a local version synchronized with the server through headphones. Taking inspiration from collaborative software
development tools, which provide version control, such as Git and Mercurial, performances in CodeBank involve ‘pulling’
codes from the server-side central repository to listen to changes before ‘pushing’ the snippet back to the server.


***

## CineVivo : Livecoding Language for Visuals (https://www.semanticscholar.org/paper/CineVivo%3A-a-mini-language-for-live-visuals-Rodr%C3%ADguez-Betancur/b80199b2868e0cbac2165bc4fcf408cadb31a76e)

**Abstract**

CineVivo is a concept tool for live visual performance where code-text can become a second layer of communication and visual information. CineVivo is a mini-language ongoing development in OpenFrameworks by Esteban Betancur. Th is concept-tool has also been explored and exploded by connecting with other open sources platforms such as Supercollider, Chuck, and Tidal using OSC protocol. The following paper presents an overview of the conceptual framework, and the technical speci ﬁ cations embedded in CineVivo, as well as a deep description of MOTHER, an electronic literature live-performance where CineVivo was used.


***

## What Am I Looking At?: An Approach to Describing the Projected Image in Live Coding Performance (https://www.semanticscholar.org/paper/What-Am-I-Looking-At-%3A-An-Approach-to-Describing-in-Lawson/bbe3c07f480a309ed771c72a1554c8a341140e37)

**Abstract**

The authors investigate and deconstruct a live coding performance’s projected image to develop an approach for describing
what is within that projected frame. They use Roland Barthes, Michel Foucault, and Vilém Flusser as models for
constructing a descriptive framework using text, graphics, annotation, interface, and images.


## Sardine: A Modular Python Live Coding Environment (https://iclc.toplap.org/2023/catalogue/paper/sardine-a-modular-python-live-coding-environment.html)

**Abstract**

Sardine is a live coding environment and library for Python 3.10+ focusing on the modularity and extensibility of several base components (clocks, parsers, handlers). Sardine has been designed to be easily integrated with existing live coding environments as both a tool for experimentation and a demonstration of various live coding techniques: temporal recursion, patterning, integration in various hardware and software setups. Although the tool is still in active early development, it has already been used in multiple public performances and algoraves, partly enabled by its support for MIDI IN/Out, OSC IN/Out and SuperCollider/SuperDirt one-way communication through OSC.This paper is dedicated to the introduction of the Sardine system, and the explanation of the main guidelines currently followed by contributors to the project. It will also present the preliminary results of our work through practical realisations that served as experimental validation during the early stages of development.

## Reproducible Musical Analysis of Live Coding Performances Using Information Retrieval: A Case Study on the Algorave 10th Anniversary (https://iclc.toplap.org/2023/catalogue/paper/reproducible-musical-analysis-of-live-coding-performances-using.html)

**Abstract**

We present a reproducible music information retrieval (MIR) study on 133 performances from the 10th anniversary of Algorave. Our aim in this paper is to provide a reproducible framework for computational analysis of musical performances. Here, we present a tool for analysing acoustical characteristics and for visualizing the musical structure from performances of one algorave event. Our musical analysis of the live coding performances highlights the musical diversity within the live coding community to a broader scientific audience. At the same time, we expect that the algoravers will gain insights on their own musical practices through the computational analysis of the musical structure of their performances. In concerning ourselves with reproducibility, our intention is to motivate more researchers to analyse musical practices of other under-represented music communities. As a basic tool for reproducibility we construct a pipeline for analysing performances using Python within a Jupyter notebook. To make this reproducible on different computers we wrapped the whole workflow setup into a docker image. We represent the results of our analysis as a series of plots of different kinds. These plots present both overviews of the entire repertory in compact form, and comparisons of individual pieces in more detail. In learning one can use such visualization as a means for raising awareness on one's evolution of the musical outcome. In performance this visualization can be developed to a real-time and possibly an interactive tool which informs the coder about the musical outcome of a live set on-the-fly. Finally, we reflect on how and to what extent such MIR studies can provide valuable insights in live coding performance practices, while also considering the limitations faced when dealing with such large parameter spaces in human machine musicianship.

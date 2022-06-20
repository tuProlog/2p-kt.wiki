2P-Kt is a Kotlin-based and multi-platform reboot of [tuProlog](https://www.cs.nmsu.edu/ALP/2013/10/tuprolog-making-prolog-ubiquitous/).
It consists of an open ecosystem for symbolic artificial intelligence (AI), and, in particular, logic-based technologies.

In this page, we briefly summarise the purpose, the functionalities, the intended userbase, and the potential of 2P-Kt.

## Purpose

2P-Kt consists of a pool of interrelated libraries for logic programming (LP).
It aims at helping mainstream developers to exploit LP in their software, as well as logic programmers to develop new logic-based technologies
without having to rely on Prolog, or rewriting everything from scratch.
It also aims at providing portable and easy-to-use user interfaces for logic solvers: in this sense, 2P-Kt may also act as an ordinary Prolog interpreter.

Finally, 2P-Kt aims at widening its support to cover increasingly many aspects of LP.
It does so by enforcing modularity and by easing reusability and extensibility.
In this way, developers may support novel LP facilities by building upon the previous ones constructed so far.

## Functionalities

It currently supports basic knowledge-representation (via logic terms and Horn clauses) and -manipulation (via substitutions, unification, indexing, etc.), as well as inference (e.g. deductive, concurrent, or probabilistic).

As shown in the [project map](https://github.com/tuProlog/2p-kt/raw/master/.img/project-map.png), 2P-Kt currently focuses on supporting knowledge representation and automatic reasoning through logic programming, by featuring:

* a module for logic terms and clauses representation, namely `core`,

* a module for logic unification representation, namely `unify`,

* a module for in-memory indexing and storing logic theories, as well as other sorts of collections of logic clauses, namely `theory`,

* a module providing generic API for resolution of logic queries, namely `solve`, coming with several implementations 
(e.g. `solve-classic` and `solve-streams`, targetting Prolog ISO Standard compliant resolution),

* a module providing generic API for the probabilistic resolution of logic queries via _probabilistic logic programming_
  (PLP), namely `solve-plp`, coming with an implementation targetting [ProbLog](https://dtai.cs.kuleuven.be/problog/) 
  (`solve-problog`)
  - leveraging on module `:bdd`, which provides a multi-platform implementation of [binary decision diagrams](https://en.wikipedia.org/wiki/Binary_decision_diagram) (BDD) 
  - further details are provided in [this paper](http://ceur-ws.org/Vol-3078/paper-29.pdf)

* a module providing OR-concurrent resolution facilities, namely `solve-concurrent`, 
    
* a number of modules (i.e., the many `dsl-*` modules) supporting a Prolog-like, Domain Specific Language (DSL) 
aimed at bridging the logic programming with the Kotlin object-oriented \& functional environment,
    - further details are provided in [this paper](http://ceur-ws.org/Vol-2706/paper14.pdf)

* two parsing modules: one aimed at parsing terms, namely `parser-core`, and the other aimed at parsing theories, 
namely `parser-theory`,

* two serialisation-related modules: one aimed at (de)serialising terms and clauses, namely `serialize-core`, and the 
other aimed at  (de)serialising terms theories, namely `serialize-theory`,

* a module for using Prolog via a command-line interface, namely `repl`,

* a module for using Prolog via a graphical user interface (GUI), namely `ide`,

* a module for using PLP (and, in particular, ProbLob) via a GUI, namely `ide-plp`.
    
The modular, unopinionated architecture of 2P-Kt is deliberately aimed at supporting and encouraging extensions towards 
other sorts of logic-based technologies (than Prolog)---such as ASP, tabled-inference, etc.

## Userbase

As a pool of libraries, 2P-Kt is meant to be used by developers.
However, command-line and graphical user interfaces are available as well, to support the execution of ordinary logic interpreters, such as the Prolog one.

Which kinds of developers/users really depends on which particular functionality of 2P-Kt one is taking into consideration.
Developers may be either willing to exploit logic representation, unification, or inference in their software, or they may be willing to construct novel logic-based technologies by altering/extending the way logic representation, unification, or inference work by default.
Users may consist of logic programmers willing to exploit the supported means for logic representation, unification, or inference---either as libraries or as graphical/command-line applications.

To maximise the potential audience of 2P-Kt, we currently support both the JVM, and JS platforms -- which implies, the Windows, Mac Os, Linux, and Android operative systems --, whereas Python support is under development (cf. [2ppy](https://github.com/tuProlog/2ppy)).

## Impact

The 2P-Kt technology may impact on many research areas.

As far as LP is concerned, 2P-Kt provides a well-grounded technological basis for implementing/experimenting/extending the many solutions proposed in the literature -- e.g., abductive inference, rule induction, probabilistic reasoning, labelled LP -- to make them reusable as individual mechanisms.

However, 2P-Kt is also being considered as the technological basis of many contributions involving
- multi-agent systems (as it enables the implementation of custom BDI agents)
- coordination (as it enables the implementation of custom tuple spaces/centres)
- planning (as it enables the implementation of custom planners)
- inductive logic programming (as it enables the implementation of custom inducers)
- and so on and so forth.

Finally, 2P-Kt is being exploited as a didactic tool within the scope of the [Intelligent System Engineering course](https://www.unibo.it/it/didattica/insegnamenti/insegnamento/2021/455810), where it allows teachers to let students practice (via coding) with low-level aspects of LP (cf. the [slides of the course](https://apice.unibo.it/xwiki/bin/view/Courses/Ise2122M3/Slides)).
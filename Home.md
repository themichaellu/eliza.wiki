### What is Eliza?

Eliza is an autonomous, intelligent entity. The agent receives input in the form of a string consisting of English phrases or sentences. It then parses and interprets the string and forms an appropriate response in form of both an action and an output string. There are plans for voice integration in form of CMU SPhinx 4 for STT and Mary for TTS but this is not a priority at the moment.

### How does Eliza work?

Eliza can be separated into three main components. 
* Core Interpreter
* Memory
* Heuristics

More information can be found in the related sidebar topics.

### Why the choice in technologies?

I chose Clojure as my language of choice when designing Eliza almost purely because of it's metaprogramming capabilities as well as the JVM's wealth of libraries. Scala was in the front-running but due to Clojure's Lisp ancestry, I was willing to learn a new language for the potential benefits in reflective programming. It is possible that I will introduce Scala in the future for easier integration with current ecosystems and distributed processing using Spark.

I was inclined to use HyperGraphDB due to the relatively novel concepts of hypergraph in artificial intelligence. The use of meta-hyperarcs to represent schematas was something I wanted to explore. 

More information can be found in the sidebar.
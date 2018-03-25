## 1. Details

* Location: Boğaziçi Northern Campus - BM, A5
* Date: 19 March 2018
* Time: 15:10 - 16:00

### Attendees

* Gökhan Tekel
* Didem Öngü
* Hamdi Özgür Akaoğlu
* Nazmican Çalık
* Yusuf Kalaycı
* Serkan Özel
* Kemal Tulum
* Galip Ümit Yolcu
* Oğuz Kaan Yüksel

![](https://lh3.googleusercontent.com/nfhAhM3tM4SX7vkQ8HVWXwoYSt-9-_n4JnAsamVKqqb670mXiN4YijTNLiuh8fkapa_j6rERs5Yn)

## 2. Agenda

* **2.0.** Status update.
* **2.1.** Discuss whether we need non-entity types in `Class Diagrams`.
* **2.2.** Discuss the general structure of the `Sequence Diagrams`.
* **2.3.** Review and reschedule current distribution of the tasks.

## 3. Discussion

* **3.0.** Due to the learning curve of the `System Designing`, we spend much of energy and time on grasping the fundamental ideas. Even though not much is prepared in terms of deliverable documents, the general idea of `Class Diagrams`, `Sequence Diagrams` and their purpose, how they convey information about the system are slowly sinking down to everyone's minds.
* **3.1.** There are wide-range of ideas and opinions about the use of the `Class Diagrams` among the web, the class we are having, **The Customer**, **The Boss** and finally among our team. The main issue we should focus on is that `Class Diagrams` _conveys some form of information_ and `Class Diagrams` _are essentially thinking tools_ (same can be said about `Sequence Diagrams` and other _UML diagrams_). With that being said, ranging ideas stems from the fact that `Class Diagrams` can be used to represent different levels of abstraction of the system and data flow of the system. Main level of abstractions commonly we have in our minds can be named as follows: _Conceptual Perspective, Specification Perspective and Implementation Perspective_.

  * **3.1.1.** **Conceptual perspective**: The diagrams are interpreted as describing things in the real world. Thus, if you take the conceptual perspective you draw a diagram that represents the concepts in the domain under study. These concepts will naturally relate to the classes that implement them. The conceptual perspective is considered language-independent.
  * **3.1.2.** **Specification perspective**: The diagrams are interpreted as describing software abstractions or components with specifications and interfaces but with no commitment to a particular implementation. Thus, if you take the specification perspective we are looking at the interfaces of the software not the implementation.
  * **3.1.3.** **Implementation perspective**: The diagrams are interpreted as describing software implementations in a particular technology and language. Thus, if you take the implementation perspective we are looking at the software implementation.
  * **3.1.4.** We can use class diagrams in different development phases of a software development lifecycle and typically by modeling class diagrams in three different perspectives (levels of detail) progressively as we move forward from _Conceptual to Specification to Implementation_.
  * **3.1.5.** Most of us are thinking in between _Conceptual_ and _Specification_ perspectives. Since we are at the start of our design process, we mainly agreed upon that we should use _Conceptual_ perspective. Note that _Conceptual_ perspective is closer to _only-entity_ type of classes _UML Diagram_ whereas _Specification_ perspective is closer to _entity + boundary + controller (ECB)_ and finally _Implementation_ perspective adds implementation detail classes to the _Conceptual_ and _Specification_ perspectives.

* **3.2.** As noted in **3.1.** remember that `Sequence Diagrams` _conveys some form of information_ about the system and they _are essentially thinking tools_. They contain some form of information flow among our classes and our sub-systems and they clarify that flow of information in our `System Design`. They are not just some things that _have absolute rigid form_ but they are _concepts, ideas, flows of information_ (same can also be said about `Class Diagrams` and other _UML diagrams_). Thus, the discussion on **3.1.** about the different perspectives is also valid for the `Sequence Diagrams`.

  * **3.2.1.** We constructed a particular `Sequence Diagram` together from scratch and reached a consensus on how to design a `Sequence Diagram` on topics such as whether will we add _managers_, whether will we add _entity classes_, what kind of information we should demonstrate on flows in _Sequence Diagrams_ and what kind of information is unnecessary. 
  * **3.2.2.** _Managers_ will be used throughout the `Sequence Diagrams` and they represents the controllers on ECB concept. Additionally, entities and boundary objects can be used whenever they are necessary. We should determined and state information flow clearly and in accordance with our `System Design`. Moreover, we should clarify usage of the _actors_ in our `Sequence Diagrams`.

* **3.3.** We tried to move our available resources to tasks at hand about `Class Diagrams` and `Sequence Diagrams` in a balanced fashion as stated on **4. Actions**.

## 4. Actions

|    ID    | Who | What | Deadline | Estimated Workload |
| :------: | :-: | :--: | :------: | :----------------: |
| **4.1.** | Oğuz Kaan Yüksel & Galip Ümit Yolcu & Nazmican Çalık | Get additional feedback on `Class Diagrams` | 20 March 2018 - 23:59 | 30 mins |
| **4.2.** | Nazmican Çalık & Hamdi Özgür Akaoğlu & Yusuf Kalaycı | `Class Diagrams` | 24 March 2018 - 23:59 | 10 hours |
| **4.3.** | Gökhan Tekel & Didem Öngü & Serkan Özel & Kemal Tulum & Galip Ümit Yolcu | `Sequence Diagrams` | 24 March 2018 - 23:59 | 20 hours |
| **4.4.** | Serkan Özel & Oğuz Kaan Yüksel | Review `UML Modeling` process | 25 March 2018 - 23:59 | 5 hours |
| **4.5.** | Oğuz Kaan Yüksel | Research on `System Modeling` | 23 March 2018 - 23:59 | 2 hours |

## 5. Status

|    ID    | Deadline | Finished on | Status | Workload |
| :------: | :------: | :---------: | :----: | :------: |
| **4.1.** |  |  |  |  |
| **4.1.** |  |  |  |  |

* **5.1.** Status 1
* **5.2.** Status 2

## 6. Resources

* **6.1.** [What is Class Diagram?](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-class-diagram/)
* **6.2.** [Wikipedia - Class Diagrams](https://en.wikipedia.org/wiki/Class_diagram)
* **6.3.** [Do classes in an UML class diagram always translate to entities in a conceptual data model? - Stack Overflow](https://stackoverflow.com/questions/13130781/do-classes-in-an-uml-class-diagram-always-translate-to-entities-in-a-conceptual)
* **6.4.** [What is Sequence Diagram?](https://www.visual-paradigm.com/guide/uml-unified-modeling-language/what-is-sequence-diagram/)
* **6.5.** [design - Shall the Database in a sequence diagram be represented as actor or boundary? - Software Engineering Stack Exchange](https://softwareengineering.stackexchange.com/questions/361710/shall-the-database-in-a-sequence-diagram-be-represented-as-actor-or-boundary)
* **6.6.** [design - Sequence diagrams and the Implementation - Software Engineering Stack Exchange](https://softwareengineering.stackexchange.com/questions/249731/sequence-diagrams-and-the-implementation?rq=1)
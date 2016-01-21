… co-located with: <a href="http://2015.eswc-conferences.org">Extended Semantic Web Conference 2016</a>

… sponsored by: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://www.springer.com/"><img src="http://www.springer.com/spcom/sites/sgw/images/logo.png" width="200px" title="Sponsored by Springer" alt="Sponsored by Springer"/></a>


## News ##
**The Challenge is open! Please subscribe to [the mailing list](#mailing-list) to be kept up to date.**

The ESWC-16 Challenge on Semantic Sentiment Analysis is open to everyone from industry and academia working within the sentiment analysis area. 

###  Background and Relevance for the Semantic Web community
Social media evolution has given users one important opportunity for ex- pressing, sharing and commenting their thoughts and opinions online. The information thus produced is related to many different areas such as com- merce, tourism, education, health and causes the size of the Social Web to expand exponentially.
There is a great opportunity that arises from this amount of information which is the one to automatically detect and mine the opinions of the users. This has raised further interest within the scientific community where open challenges still exist and the business world where social analysis brings sub- stantial benefits. According to an IDC survey, the amount of unstructured text occupies 80% of the digital space with respect to the 20% of the struc- tured text. Besides, there are not so many solutions that can accurately analyse the text and present insights in an understandable manner as this task is still extremely difficult. In fact, mining opinions and sentiments from natural language involves a deep understanding of most of the explicit and implicit, regular and irregular, syntactical and semantic rules proper of a language.
Existing approaches are mainly focused on the identification of parts of the text where opinions and sentiments can be explicitly expressed such as polarity terms, expressions, affect words. They usually adopt purely syntac- tical approaches and are heavily dependant on the source language of the input text. It follows that they miss many language patterns where opinions can be expressed because this would involve a deep analysis of the semantics of a sentence.

One example is constituted by the presence of implicit opinions deriving from particular use of verbs that are difficult to catch using a classical sentiment analysis tool.
As an example, a sentence such as Players of that soccer team are happy that the president has fired the coach includes the verb are that carries a positive sentiment tone happy of the expressed opinion. However, this is not enough for a complete sentiment analysis of this sentence. With classical sentiment analysis approaches we can only state that the sentence expresses a positive opinion on the event has fired and nothing else. With fine-grained sentiment analysis we can go one step deeper as it focuses on a semantic analysis of text through the use of web ontologies, semantic resources, or semantic networks, allowing the identification of opinion data which with only natural language techniques would be very difficult. Fine-Grained sentiment analysis allows, in the example above, detecting a negative opinions of the holder Players towards the subject coach.
Understanding the semantics of a sentence offers an exciting research op- portunity and challenge to the Semantic Web community as well. In fact, the Fine-Grained Sentiment Analysis Challenge aims to go beyond a mere word-level analysis of text and provides novel methods to opinion mining and sentiment analysis that can transform more efficiently unstructured tex- tual information to structured machine-processable data, in potentially any domain.
By relying on large semantic knowledge bases and Semantic Web best practices and techniques, fine-grained sentiment analysis steps away from blind use of keywords, simple statistical analysis based on syntactical rules, but rather relies on the implicit features associated with natural language concepts. Unlike purely syntactical techniques, semantic sentiment analysis approaches are able to detect also sentiments that are implicitly expressed within the text.


### Call for contributions: essentials
A call for contributions will be prepared according to ESWC challenge track guidelines. It will require participant to submit their system as well as a paper describing their approach, which will undergo a peer-review process. Submissions must include:

1. Abstract: no more than 200 words.

2. Paper: containing the details of the system, including why the system is innovative, which features or functions the system provides, what design choices were made and what lessons were learned, how the se- mantics has been employed and which tasks the system addresses. The paper should be up to 8 pages length.

3. Web Access: applications should be either accessible via the web or downloadable. If an application is not publicly accessible, password must be provided for reviewers. A short set of instructions on how to use the application should be provided as well.

4. If accepted, the authors will have the possibility to present a poster and a demo advertising their work or networking during a dedicated session.

Papers are submitted in PDF format via the [challenge's EasyChair submission pages](to add easychair address of the challenge). 

### Possible Important Dates
* **March 11, 2016, 23:59 (Hawaii time)**: Submissions due
* **April 5, 2016, 23:59 (Hawaii time)**: Notification
* **May 31 - June 4, 2016**: The Challenge takes place at ESWC-16

### Challenge Criteria
This challenge focuses on the introduction, presentation, development and discussion of novel approaches to semantic sentiment analysis. Participants will have to design a semantic opinion-mining engine that exploits Semantic Web knowledge bases, e.g., ontologies, DBpedia, etc., to perform multi- domain sentiment analysis. The main motivation for this challenge is to go beyond a mere word-level analysis of natural language text and provide novel semantic tools and techniques that allow a more efficient passage from (unstructured) natural language to (structured) machine-processable data in potentially any domain.
The submitted systems must provide an output according to Semantic Web standards (RDF, OWL, etc.). Systems must have a semantic flavour (e.g., by making use of Linked Data or known semantic networks within their core functionalities) and authors need to show how the introduction of semantics improves the precision of their methods. Existing natural language processing methods or statistical approaches can be used too as long as the semantics plays a role within the core approach and improves the precision (engines based merely on syntax/word-count will be excluded from the com- petition). The target language is English and multi-language capability is a plus.

### Tasks
The Fine-Grained Sentiment Analysis Challenge is defined in terms of differ- ent tasks. The first task is elementary whereas the others are more advanced.

### Task #1: Polarity Detection
The basic task of the challenge is binary polarity detection. The proposed semantic opinion-mining engines will be assessed according to precision, recall and F-measure of detected polarity values (positive OR negative) for each review of the evaluation dataset. Participants can assume that there will be no neutral reviews. 
The output format for such a task is the following:

### Task #1
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<Sentences>
    <sentence id="apparel_0">
        <text>
            GOOD LOOKING KICKS IF YOUR KICKIN IT OLD SCHOOL LIKE ME. AND COMFORTABLE. AND RELATIVELY CHEAP. I’LL ALWAYS KEEP A PAIR OF STAN SMITH’S AROUND FOR WEEKENDS
        </text>
        <polarity>
        positive
        </polarity>
    </sentence>
    <sentence id="apparel_1">
        <text>
            These sunglasses are all right. They were a little crooked, but still cool..
        </text>
        <polarity>
        positive
        </polarity>
    </sentence>

```


### Task #2: Aspect-Based Sentiment Analysis
The output of this Task will be a set of aspects of the reviewed product and a binary polarity value associated to each of such aspects. So, for ex- ample, while for the Task #1 an overall polarity (positive or negative) is expected for a review about a mobile phone, this Task requires a set of aspects (such as ‘speaker’, ‘touchscreen’, ‘camera’, etc.) and a polarity value (positive OR negative) associated with each of such aspects. Engines will be assessed according to both aspect extraction and aspect polarity detection using precision, recall and F-measure similarly as performed during the first Concept-Level Sentiment Analysis Challenge held during ESWC2014 and re- proposed at SemEval 2015 [Task12](http://www.alt.qcri.org/semeval2015/task12/).

### Task #3: Semantic Sentiment Retrieval
The output of this Task will be a list of entities ordered by strength of pos- itive judgements of any of their features. As an example, given an input list of reviews on smartphones, create a structured output of each review where smartphones are listed together with their features and opinions on each of them. This task includes Information Retrieval (detect features of given entities), Named Entity Recognition (detect smartphone models within the review possibly using some sort of knowledge base), Sentiment Analysis (aggregate features opinions for the entity sentiment for either overall or fea- ture based retrieval).

### Task #4: Frame entities Identification
The Challenge focuses on semantic fine-grained sentiment analysis. This means that the proposed engines must work beyond word/syntax level, hence addressing a concepts/semantics perspective. This task will evaluate the ca- pabilities of the proposed systems to identify the objects involved in a typical opinion frame according to their role: holders, topics, opinion concepts (i.e. terms referring to highly polarised concepts). For example, in a sentence such as The mayor is loved by the people in the city, but he has been criti- cized by the state government4, an approach should be able to identify that the people and state government are the opinion holders, is loved and has been criticized represent the opinion concepts, mayor identifies a topic of the opinion and that there are two different opinion polarities mentioned in the sentence. The proposed engines will be evaluated according to precision, recall and F-measure.

### Task #5: Implicit Opinions related to Verbnet verbs and roles
A human would easily understand that the people referred to by the sentence People hope that the President will resign have a rather negative opinion on the President because they envision his/her resignation. This simple sentence however lacks of terms explicitly indicating a positive or negative opinion, e.g. about the President, making it hard for a NLP-based tool to catch it. However, the term hope evokes a positive attitude towards what is referred to by the subordinate proposition the President will resign. This means that people refers to the holder of a positive opinion about a possible resign event (i.e., main topic) whose agent is the President (i.e. a subtopic). Intuitively, a subtopic is an entity that is indirectly targeted by an opinion sentence. In this case the opinion holder indirectly expresses an opinion on the President, while it directly expresses an opinion on a resign event. Being a resignation a generally negative event for its agent, a positive judgement of it implies a negative one on its agent. In this task a list of VerbNet verbs roles (around 20 verbs will be indicated by the challenge chairs) should be annotated and the developed algorithm should take into account the annotated resource in order to answer to sentences as the one mentioned at the beginning of this section. Challengers might have a look at a similar research paper5 where a resources called Sentilonet and a tool Sentilo have been developed for the same purpose. The expected output should be a polarity value (positive, neg- ative) on detected VerbNet roles of identified verbs in the sentences included in the list of selected verbs.

### Evaluation
#### Subjective evaluation
A subjective evaluation will be performed by three members of the Committee.
For each system, reviewers will give a numerical score within the range [1-10] and details motivating their choice. The scores will be given to the following aspects:

1. Use of common-sense knowledge and semantics;

2. Computational time;

3. Graphical interface - including the number of features that is possible to query, usability of the system, appealing of the user interface;

4. Innovative nature of the approach including multi-language capabilities.

### Objective evaluation
For systems that can be tuned with different parameters, please indicate a range of up to 5 sets of settings. Settings with the best precision, recall, F-measure will be considered for judgment. The objective evaluation will be performed according to precision, recall, and F-measure analysis.

###Input and output format
Below, the input and output formats for the different tasks are presented. Both the input and the output syntaxes (presented in the next section) have been inspired to the ones used in the SemEval 2015 Workshop.

### Task #1
```xml
<sentence id='17'>
    <text>
    The long build-up given to their anticipated shoot out with Victor 
    Frankenstein is a dead end.
    </text>
    <polarity>0</polarity>
</sentence>
<sentence id='18'>
    <text>
    Koontz finds his footing in the final chapters, a Lovecraftian 
    showdown between Frankenstein and his  artificial creations inside a 
    series of tunnels beneath a dump.
    </text>
    <polarity>1</polarity>
</sentence>
```

In the training set every attributes will be filled, while in the test set, the “polarity” attribute will be set to “null” and it must be filled by the participant.

### Task #2
```xml
<Review rid="1199480">
    <sentences>
      <sentence id="1199480:0">
        <text>Not sure where the previous reviewer, lonk, dined, but 
Saul is in a great neighborhood and has great food!</text>
          <Opinions>
            <Opinion target="neighborhood" category="LOCATION#GENERAL" 
            polarity="positive" from="74" to="86"/>
            <Opinion target="food" category="FOOD#QUALITY" 
            polarity="positive" from="101" to="105"/>
          </Opinions>
      </sentence>
      <sentence id="1199480:1">
        <text>I've been there three times and have always had 
        wonderful experiences.</text>
          <Opinions>
            <Opinion target="NULL" category="RESTAURANT#GENERAL" 
            polarity="positive" from="0" to="0"/>
          </Opinions>
      </sentence>
      <sentence id="1199480:2">
        <text>I'd highly recommend it for a special occasion -- it provides 
and intimate setting and nice service.</text>
          <Opinions>
            <Opinion target="setting" category="AMBIENCE#GENERAL" 
            polarity="positive" from="75" to="82"/>
            <Opinion target="service" category="SERVICE#GENERAL" 
            polarity="positive" from="92" to="99"/>
            <Opinion target="NULL" category="RESTAURANT#MISCELLANEOUS" 
            polarity="positive" from="0" to="0"/>
          </Opinions>
        </sentence>
      </sentences>
</Review>
```

In the training set every attributes will be filled, while in the test set, the “Opinions” tag will be empty and it must be completed by the participant.

### Task #3
```xml
<sentence id='1'>
  <text>
    Robert thinks that Alex is a good and smart guy and Anna is a bad player.
  </text>
  <frame>
    <holder value="Robert"/>
    <topic value="Alex"/>
    <opinion value="good">
      <polarity>positive</polarity>
    </opinion>	
  </frame>
  <frame>
    <holder value="Robert"/>
    <topic value="Alex"/>
    <opinion value="smart">
      <polarity>positive</polarity>
    </opinion>
  </frame>
  <frame>
    <holder value="Robert"/>
    <topic value="Anna"/>
    <opinion value="bad">
      <polarity>negative</polarity>
    </opinion>
  </frame>
</sentence>
```

In the training set every attributes will be filled, while in the test set, the “Frame” tag will be empty and it must be completed by the participant.
The output format is basically equivalent to the training set with the difference that the value for polarity, aspects and the associated polarity, holder, topics and oew will be automatically filled by the system.

###Judging and Prizes
We propose four awards, one based on the subjective criteria and the others based on the objective criteria:

1. Subjective: the system with the highest average score in items 1-4 above; 


2. Objective: the system with the highest score in precision, recall and F-measure analysis for task 1.


3. Objective: the system with the highest score in precision, recall and F-measure analysis for task 2.


4. Objective: the system with the highest score in precision, recall and F-measure analysis for task 3.

After the first round of evaluation a list of runners up will be defined. A certain number of systems with the highest subjective evaluation and objective evaluation will be the finalists and will have to present their work in a conference session. The exact number will depend on the scores they get and on the Conference policy. They will have a slot of approximately 15 minutes. The judges will be present and will evaluate again the systems in more detail. The judges will then meet in private to discuss the entries and to determine the final standings, one for subjective and the other for objective scores.

###How to Participate
The following information has to be provided:
* Abstract: no more than 200 words.
* Description: It should contain the details of the system, including why the system is innovative, how it uses Semantic Web, which features or functions the system provides, what design choices were made and what lessons were learned. The description should also summarize how participants have addressed the evaluation tasks. Papers must be submitted in PDF format, following the style of the Springer's Lecture Notes in Computer Science ([LNCS](http://www.springer.com/computer/lncs/lncs+authors)) series, and not exceeding 12 pages in length.
* Web Access: The application can either be accessible via the web or downloadable. If the application is not publicly accessible, password must be provided. A short set of instructions on how to use the application should be provided as well.


###Organizers
* **Mauro Dragoni**, FBK, Italy (_dragoni@fbk.eu_)
Mauro Dragoni is a Post Doctoral Researcher at Fondazione Bruno Kessler in Trento since 2011. He received his Ph.D. degree in Computer Science from the Universita` degli Studi di Milano in 2010 and his major research interests concern the Computational Intelligence and Knowl- edge Management fields applied to the Information Retrieval, Ontology Matching, and Sentiment Analysis topics. In particular, he focuses on applying state of the art research paradigms to the implementation of real-world knowledge management systems. He co-organized the ESWC 2015 edition of Challenge on Concept-Based Sentiment Analysis and participated at the 2014 edition by winning the awards of Most Innovative System and Best Performer on the Aspect-Based Sentiment Analysis task.


* **Diego Reforgiato Recupero**, CNR, Italy (_diego.reforgiato@istc.cnr.it_) 
Diego Reforgiato Recupero is an Associate Professor at the University of Cagliari, working on Semantic Web and Natural Language Processing. In 2005 he was awarded a 3 year Post Doc fellowship with the University of Maryland where he won the Computer World Horizon Award in the USA for the best research project on OASYS, an opinion analysis system commercialized by SentiMetrix, which he co-founded. He is a patent co-owner in the field of data mining and sentiment analysis (20100023311). Dr. Reforgiato is also a co-founder of R2M Solution, where he currently serves on the board of directors. He co-organised the ESWC 2014 and ESWC 2015 Challenges on Concept-Based Sentiment Analysis and the first edition of the Workshop on Semantic Sentiment Analysis held at ESWC 2014. He has research experience across a wide array of industrial and FP7 research projects.

### Program Committee
* Aldo Gangemi, University of Paris13 and CNR (France and Italy)
* Valentina Presutti, CNR (Italy)
* Malvina Nissim, University of Bologna (Italy)
* Giuseppe Di Fabbrizio, Amazon Inc. (USA)
* Hassan Saif, Open University (UK)
* Rada Mihalcea, University of North Texas (USA)
* Ping Chen, University of Houston-Downtown (USA)
* Yongzheng Zhang, LinkedIn Inc. (USA)
* Giuseppe Di Fabbrizio, Amazon Inc. (USA)
* Soujanya Poria, Nanyang Technological University (Singapore)
* Yunqing Xia, Tsinghua University (China)
* Rui Xia, Nanjing University of Science and Technology (China)
* Jane Hsu, National Taiwan University (Taiwan)
* Rafal Rzepka, Hokkaido University (Japan)
* Amir Hussain, University of Stirling (UK)
* Alexander Gelbukh, National Polytechnic Institute (Mexico)
* Bjoern Schuller, Technical University of Munich (Germany)
* Amitava Das, Samsung Research India (India)
* Dipankar Das, National Institute of Technology (India)
* Stefano Squartini, Marche Polytechnic University (Italy)
* Cristina Bosco, University of Torino (Italy)
* Paolo Rosso, Technical University of Valencia (Spain)


### MAILING LIST
To ask questions and information please join our mailing list at XXXXX
After you join the group, you can post messages to the mailing list address XXXX
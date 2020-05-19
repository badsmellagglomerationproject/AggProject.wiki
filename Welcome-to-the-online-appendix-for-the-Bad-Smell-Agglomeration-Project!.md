This wiki presents the online appendix for the work "On the Identification and Evaluation of Bad Smell Agglomerations".


# Ground Truth Selected Systems

The first column of the table presents the system name and its respective version. The second column presents its total number of lines of code, and third and fourth columns presents the number of classes of the system and the number of the methods of the system, respectively. The fifth column presents the domain that the system belong, according with the classification of Tempero et al. The last column presents the total number of Bad Smell found in the system.

![Systems Belonging to Ground Truth](https://github.com/badsmellagglomerationproject/BadSmellAgglomerationProject/blob/master/SystemTable.PNG)

Ewan Tempero, Craig Anslow, Jens Dietrich, Ted Han, Jing Li, Markus Lumpe, Hayden Melton and James Noble 'Qualitas Corpus: A Curated Collection of Java Code for Empirical Studies' 2010 Asia Pacific Software Engineering Conference (APSEC2010), pp336–345, December 2010.

# Ground Truth Evaluation Questions

These questions are organized by the level of granularity. An instance may be of the class level or the method level. The questions are further organized by the bad smell that it address. In front of each question is the expected result to consider the instance as containing the evaluated smell. It is worth mentioning that each evaluator answered six questions for each instance evaluated, mitigating the bias of knowing which bad smell he/she is evaluating.

## Class Level Questions
### God Class
1. Does the class have more than one responsibility? Yes
2. Does the class have functionality that would fit better into other classes? Yes
3. Would splitting up the class improve the overall design? Yes
<br>
Based on: Jan Schumacher, Nico Zazworka, Forrest Shull, Carolyn Seaman, and Michele Shaw. 2010. Building empirical support for automated code smell detection. In Proceedings of the 2010 ACM-IEEE International Symposium on Empirical Software Engineering and Measurement (ESEM ’10). Association for Computing Machinery, New York, NY, USA, Article 8, 1–10. DOI:https://doi.org/10.1145/1852786.1852797

### Refused Bequest
1. Does the class use only a little of parent's behavior? Yes
2. Does the parent class provide more than a few protected members? Yes
3. Does the class is too small/simple? No
<br>
Based on: Michele Lanza, Radu Marinescu, and Stéphane Ducasse. 2005. Object-Oriented Metrics in Practice. Springer-Verlag, Berlin, Heidelberg.

## Method Level Questions
### Feature Envy
1. Does the method use directly more than a few attributes of other classes? Yes
2. Does the method use far more attributes from other classes than its own? Yes
3. Do the used "foreign" attributes belong to very few other classes? Yes

<br>
Based on: Michele Lanza, Radu Marinescu, and Stéphane Ducasse. 2005. Object-Oriented Metrics in Practice. Springer-Verlag, Berlin, Heidelberg.

### Long Method
1. Does the method have many conditional branches? Yes
2. Does the method is excessively large? Yes
3. Does the method use many variables? Yes

<br>
Based on: Michele Lanza, Radu Marinescu, and Stéphane Ducasse. 2005. Object-Oriented Metrics in Practice. Springer-Verlag, Berlin, Heidelberg.

# Downloading Ground Truth
The Ground Truth can be viewed and downloaded [Here](https://github.com/badsmellagglomerationproject/BadSmellAgglomerationProject/blob/master/agglClassified.txt)

# Cohen's d Results

This section is organized in the following way. First, the positive and negative differences are segragated. It is worth mentioning that for a pair of categories X and Y, the d value for the pair XY is the inverse of the value for the pair YX. 
For example, for the CBO metric, the pair Heterogeneous and Clean is 0.8383, and the pair Clean and Heterogeneous is 0.8383. 

Furthermore, the positive and negative results are organized by metric. <br>
Het: Heterogeneous classes<br>
Clean: Classes without bad smell<br>
HomFE: Homogeneous Feature Envy<br>
HomLM: Homogeneous Long Method<br>
IsolLC: Classes with only one smell, the Large Class<br>
IsolRB: Classes with only one smell, the Refused Bequest<br>
IsolLM: Classes with only one smell, the Long Method<br>
IsolFE: Classes with only one smell, the Feature Envy<br>

## Positive Differences
### CBO
HetAndClean;0.8383 <br>
HetAndHomFE;0.4827<br>
HetAndHomLM;0.2234<br>
HetAndIsolFE;0.7577<br>
HetAndIsolLM;0.2943<br>
HetAndIsolRB;0.7434<br>
HomFEAndClean;0.3259<br>
HomFEAndIsolFE;0.2229<br>
HomFEAndIsolRB;0.1965<br>
HomLMAndClean;1.0143<br>
HomLMAndIsolFE;0.8866<br>
HomLMAndIsolLM;0.1061<br>
HomLMAndIsolRB;0.8813<br>
IsolFEAndClean;0.1764<br>
IsolLCAndClean;1.1136<br>
IsolLCAndIsolLM;0.6373<br>
IsolLCAndIsolRB;1.0343<br>
IsolLMAndClean;0.9585<br>
IsolLMAndIsolRB;0.8162<br>
IsolRBAndClean;0.2425<br>

### WMC
HetAndClean;1.117<br>
HetAndHomFE;0.6559<br>
HetAndHomLM;0.6233<br>
HetAndIsolFE;1.0236<br>
HetAndIsolLM;0.9052<br>
HetAndIsolRB;1.0963<br>
HomFEAndClean;0.4715<br>
HomFEAndIsolFE;0.3316<br>
HomFEAndIsolLM;0.1957<br>
HomFEAndIsolRB;0.4262<br>
HomLMAndClean;0.9124<br>
HomLMAndIsolFE;0.7465<br>
HomLMAndIsolLM;0.4979<br>
HomLMAndIsolRB;0.9085<br>
IsolFEAndClean;0.2964<br>
IsolFEAndIsolRB;0.209<br>
IsolLCAndClean;1.2397<br>
IsolLCAndIsolLM;1.0945<br>
IsolLCAndIsolRB;1.221<br>
IsolLMAndClean;0.4488<br>
IsolLMAndIsolRB;0.3933<br>
IsolRBAndClean;0.1348<br>

### DIT
HetAndClean;0.3955<br>
HetAndHomFE;0.2528<br>
HetAndHomLM;0.1037<br>
HetAndIsolFE;0.3329<br>
HetAndIsolLC;0.255<br>
HetAndIsolLM;0.0308<br>
HetAndIsolRB;0.0696<br>
HomFEAndClean;0.0944<br>
HomFEAndIsolFE;0.0296<br>
HomLMAndClean;0.3879<br>
HomLMAndIsolFE;0.3062<br>
HomLMAndIsolLC;0.202<br>
IsolFEAndClean;0.0854<br>
IsolLCAndClean;0.1364<br>
IsolLMAndClean;0.4835<br>
IsolLMAndIsolRB;0.0523<br>
IsolRBAndClean;0.4482<br>

### RFC
HetAndClean;1.3022<br>
HetAndHomFE;0.7621<br>
HetAndHomLM;0.7833<br>
HetAndIsolFE;1.0912<br>
HetAndIsolLM;0.8401<br>
HetAndIsolRB;1.2588<br>
HomFEAndClean;0.7698<br>
HomFEAndIsolFE;0.4225<br>
HomFEAndIsolLM;0.0099<br>
HomFEAndIsolRB;0.6967<br>
HomLMAndClean;1.1527<br>
HomLMAndIsolFE;0.706<br>
HomLMAndIsolLM;0.1222<br>
HomLMAndIsolRB;1.1069<br>
IsolFEAndClean;0.5076<br>
IsolFEAndIsolRB;0.3971<br>
IsolLCAndClean;1.2916<br>
IsolLCAndIsolLM;0.9573<br>
IsolLCAndIsolRB;1.2558<br>
IsolLMAndClean;1.0671<br>
IsolLMAndIsolRB;1.0144<br>
IsolRBAndClean;0.1503<br>

### maxNest
HetAndClean;0.2308<br>
HetAndHomFE;0.0808<br>
HetAndHomLM;0.2537<br>
HetAndIsolFE;0.1736<br>
HetAndIsolLM;0.361<br>
HetAndIsolRB;0.3358<br>
HomFEAndClean;0.1532<br>
HomFEAndHomLM;0.1808<br>
HomFEAndIsolFE;0.0978<br>
HomFEAndIsolLM;0.3027<br>
HomFEAndIsolRB;0.273<br>
HomLMAndIsolLM;0.1753<br>
HomLMAndIsolRB;0.1235<br>
IsolFEAndClean;0.0415<br>
IsolFEAndIsolLM;0.2025<br>
IsolFEAndIsolRB;0.1695<br>
IsolLCAndClean;0.5257<br>
IsolLCAndIsolLM;0.622<br>
IsolLCAndIsolRB;0.6041<br>

## Negatives
### CBO
HetAndIsolLC;-0.3126<br>
HomFEAndHomLM;-0.3868<br>
HomFEAndIsolLC;-0.7744<br>
HomFEAndIsolLM;-0.3174<br>
HomLMAndIsolLC;-0.5709<br>
IsolFEAndIsolLC;-1.0448<br>
IsolFEAndIsolLM;-0.8222<br>
IsolFEAndIsolRB;-0.0562<br>

### WMC
HetAndIsolLC;-0.3958<br>
HomFEAndHomLM;-0.1489<br>
HomFEAndIsolLC;-0.9201<br>
HomLMAndIsolLC;-0.8982<br>
IsolFEAndIsolLC;-1.1725<br>
IsolFEAndIsolLM;-0.22<br>

### DIT
HomFEAndHomLM;-0.2002<br>
HomFEAndIsolLC;-0.0228<br>
HomFEAndIsolLM;-0.2726<br>
HomFEAndIsolRB;-0.2396<br>
HomLMAndIsolLM;-0.0979<br>
HomLMAndIsolRB;-0.0491<br>
IsolFEAndIsolLC;-0.0625<br>
IsolFEAndIsolLM;-0.4032<br>
IsolFEAndIsolRB;-0.3649<br>
IsolLCAndIsolLM;-0.2857<br>
IsolLCAndIsolRB;-0.2485<br>

### RFC
HetAndIsolLC;-0.2992<br>
HomFEAndHomLM;-0.0751<br>
HomFEAndIsolLC;-0.9082<br>
HomLMAndIsolLC;-0.9172<br>
IsolFEAndIsolLC;-1.1369<br>
IsolFEAndIsolLM;-0.6023<br>

### maxNest
HetAndIsolLC;-0.3093<br>
HomFEAndIsolLC;-0.3873<br>
HomLMAndClean;-0.0502<br>
HomLMAndIsolFE;-0.0758<br>
HomLMAndIsolLC;-0.5399<br>
IsolFEAndIsolLC;-0.4673<br>
IsolLMAndClean;-0.2758<br>
IsolLMAndIsolRB;-0.112<br>
IsolRBAndClean;-0.2097<br>






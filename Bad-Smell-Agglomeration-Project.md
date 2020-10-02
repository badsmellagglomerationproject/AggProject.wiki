This wiki presents the online appendix for the work "An Exploratory Study on Identification and Evaluation of BadSmell Agglomerations".

# Ground Truth Selected Systems

The first column of the table presents the system name and its respective version. The second column presents its total number of lines of code, and third and fourth columns presents the number of classes of the system and the number of the methods of the system, respectively. The fifth column presents the domain that the system belong, according with the classification of Tempero et al. The last column presents the total number of Bad Smell found in the system.


![Systems Belonging to Ground Truth](https://github.com/badsmellagglomerationproject/AggProject/blob/master/sistemasCerto.PNG)

<br>
Ewan Tempero, Craig Anslow, Jens Dietrich, Ted Han, Jing Li, Markus Lumpe, Hayden Melton and James Noble 'Qualitas Corpus: A Curated Collection of Java Code for Empirical Studies' 2010 Asia Pacific Software Engineering Conference (APSEC2010), pp336–345, December 2010.

# Association Rules R Script
The R Script to generate the association rules can be downloaded [Here](https://github.com/badsmellagglomerationproject/AggProject/blob/master/associationRulesGeneration.R)

## Obtained Metrics


<body>

<table border=0 cellpadding=0 cellspacing=0 width=576 style='border-collapse: collapse;table-layout:fixed;width:600pt'>
 <col width=90 span=13 style='width:48pt'>
  <tr height=20 style='height:15.0pt'>
    <th width="50%">Rule</th>
    <th>Odds Ratio</th> 
    <th>Leverage</th>
    <th>Certainty</th>
    <th>Doc</th>
    <th>Kappa</th>
    <th>Mutual Information</th>
  </tr>
   <tr height=20 style='height:15.0pt'>
    <td width="50%">LC, LM -> FE</td>
    <td>2.131</td>
    <td>0.101</td>
    <td>0.345</td>
    <td>0.181</td>
    <td>0.042</td>
    <td>0.017</td>
  </tr>
  <tr height=20 style='height:15.0pt'>
    <td width="50%">RB, LM -> FE</td>
    <td>1.587</td>
    <td>0.008</td>
    <td>0.213</td>
    <td>0.113</td>
    <td>0.032</td>
    <td>0.007</td>
  </tr>
   <tr height=20 style='height:15.0pt'>
    <td width="50%">LC, RB -> FE</td>
    <td>3.262</td>
    <td>0.020</td>
    <td>0.503</td>
    <td>0.269</td>
    <td>0.080</td>
    <td>0.040</td>
  </tr>
  <tr height=20 style='height:15.0pt'>
  <td width="50%">LC, LM, RB -> FE </td>
    <td>2.736</td>
    <td>0.007</td>
    <td>0.457</td>
    <td>0.232</td>
    <td>0.029</td>
    <td>0.025</td>
  </tr>
</table>
</body>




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
The Ground Truth can be viewed and downloaded [Here](https://github.com/badsmellagglomerationproject/AggProject/blob/master/agglomerations.csv)

# Cohen's d Results

This section is organized in the following way. For each evaluated metric, we present one table containing the original d values calculated, without taking its module. It is worth mentioning that for a pair of categories X and Y, the d value for the pair XY is the inverse of the value for the pair YX. 
For example, for the CBO metric, the pair Heterogeneous and Clean is 0.8322, and the pair Clean and Heterogeneous is -0.8322. This can be interpreted as Heterogeneous classes having a statistical higher mean than Clean classes.

## CBO


<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">
<head>

</head>

<body>

<table border=0 cellpadding=0 cellspacing=0 width=576 style='border-collapse:
 collapse;table-layout:fixed;width:432pt'>
 <col width=64 span=9 style='width:48pt'>
 <tr height=20 style='height:15.0pt'>
  <td class=xl1513443 width=64 style='width:48pt'>Agg.<span
  style='display:none'>Type</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Heteroge<span
  style='display:none'>neous</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousFE</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousLM</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedLC</td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedR<span
  style='display:none'>B</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedFE</td>
  <td class=xl1513443 width=64 style='width:48pt'>IsolatedL<span
  style='display:none'>M</span></td>
  <td class=xl1513443 width=64 style='width:48pt'>Clean</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>Heterogeneous</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>0.5019</td>
  <td class=xl1513443>0.0922</td>
  <td class=xl1513443>-0.3212</td>
  <td class=xl1513443>0.7438</td>
  <td class=xl1513443>0.7677</td>
  <td class=xl1513443>0.2888</td>
  <td class=xl1513443>0.8322</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1513443>-0.5019</td>
  <td class=xl1513443>~</td>
 <td class=xl1513443>-0.4433</td>
  <td class=xl1513443>-0.7633</td>
  <td class=xl1513443>0.1750</td>
  <td class=xl1513443>0.2133</td>
  <td class=xl1513443>-0.3432</td>
  <td class=xl1513443>0.3040</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1513443>-0.0922</td>
  <td class=xl1513443>0.4433</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>-0.4150</td>
  <td class=xl1513443>0.7185</td>
  <td class=xl1513443>0.7445</td>
  <td class=xl1513443>0.2019</td>
  <td class=xl6313443>0.8161</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1513443>0.3212</td>
  <td class=xl1513443>0.7633</td>
  <td class=xl1513443>0.4150</td>
  <td class=xl1513443>~</td>
  <td class=xl6313443>0.9682</td>
  <td class=xl6313443>0.9867</td>
  <td class=xl1513443>0.6071</td>
  <td class=xl6313443>1.0373</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1513443>-0.7438</td>
  <td class=xl1513443>-0.1750</td>
  <td class=xl1513443>-0.7185</td>
  <td class=xl1513443>-0.9682</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>0.0741</td>
  <td class=xl1513443>-0.7915</td>
  <td class=xl1513443>0.2302</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1513443>-0.7677</td>
  <td class=xl1513443>-0.2133</td>
  <td class=xl1513443>-0.7445</td>
  <td class=xl1513443>-0.9867</td>
  <td class=xl1513443>-0.0741</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>-0.8182</td>
  <td class=xl1513443>0.1539</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1513443>-0.2888</td>
  <td class=xl1513443>0.3432</td>
  <td class=xl1513443>-0.2019</td>
  <td class=xl1513443>-0.6071</td>
  <td class=xl1513443>0.7915</td>
  <td class=xl1513443>0.8182</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>0.9083</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>Clean</td>
  <td class=xl1513443>-0.8322</td>
  <td class=xl1513443>-0.3040</td>
  <td class=xl1513443>-0.8161</td>
  <td class=xl1513443>-1.0373</td>
  <td class=xl1513443>-0.2302</td>
  <td class=xl1513443>-0.1539</td>
  <td class=xl1513443>-0.9083</td>
  <td class=xl1513443>~</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
 </tr>
 <![endif]>
</table>

</div>
</body>

</html>

## WMC
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>
</head>

<body>

<table border=0 cellpadding=0 cellspacing=0 width=576 style='border-collapse:
 collapse;table-layout:fixed;width:432pt'>
 <col width=64 span=9 style='width:48pt'>
 <tr height=20 style='height:15.0pt'>
   <td class=xl1515424 width=64 style='width:48pt'>Agg.<span
  style='display:none'>Type</span></td>
  <td class=xl1515424 width=64 style='width:48pt'>Heteroge<span
  style='display:none'>neous</span></td>
  <td class=xl1515424 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousFE</span></td>
  <td class=xl1515424 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousLM</span></td>
  <td class=xl1515424 width=64 style='width:48pt'>IsolatedLC</td>
  <td class=xl1515424 width=64 style='width:48pt'>IsolatedR<span
  style='display:none'>B</span></td>
  <td class=xl1515424 width=64 style='width:48pt'>IsolatedFE</td>
  <td class=xl1515424 width=64 style='width:48pt'>IsolatedL<span
  style='display:none'>M</span></td>
  <td class=xl1515424 width=64 style='width:48pt'>Clean</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>Heterogeneous</td>
  <td class=xl1515242>~</td>
  <td class=xl1515424>0.6334</td>
  <td class=xl1515424>0.5065</td>
  <td class=xl1515424>-0.4505</td>
  <td class=xl6315424>1.0158</td>
  <td class=xl6315424>0.9722</td>
  <td class=xl1515424>0.8504</td>
  <td class=xl6315424>1.0378</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1515424>-0.6334</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.2322</td>
  <td class=xl1515424>-0.9220</td>
  <td class=xl1515424>0.4070</td>
  <td class=xl1515424>0.3460</td>
  <td class=xl1515424>0.1905</td>
  <td class=xl1515424>0.4554</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1515424>-0.5065</td>
  <td class=xl1515424>0.2322</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.8380</td>
  <td class=xl1515424>0.8710</td>
  <td class=xl1515424>0.7836</td>
  <td class=xl1515424>0.5497</td>
  <td class=xl1515424>0.8817</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1515424>0.4505</td>
  <td class=xl1515424>0.9220</td>
  <td class=xl1515424>0.8380</td>
  <td class=xl1515424>~</td>
  <td class=xl6315424>1.1569</td>
  <td class=xl6315424>1.1306</td>
  <td class=xl6315424>1.0578</td>
  <td class=xl6315424>1.1759</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1515424>-1.0158</td>
  <td class=xl1515424>-0.4070</td>
  <td class=xl1515424>-0.8710</td>
  <td class=xl1515424>-1.1569</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.1235</td>
  <td class=xl1515424>-0.3478</td>
  <td class=xl1515424>0.1365</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1515424>-0.9722</td>
  <td class=xl1515424>-0.3460</td>
  <td class=xl1515424>-0.7836</td>
  <td class=xl1515424>-1.1306</td>
  <td class=xl1515424>0.1235</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.2418</td>
  <td class=xl1515424>0.2291</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1515424>-0.8504</td>
  <td class=xl1515424>-0.1905</td>
  <td class=xl1515424>-0.5497</td>
  <td class=xl1515424>-1.0578</td>
  <td class=xl1515424>0.3478</td>
  <td class=xl1515424>0.2418</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>0.4086</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>Clean</td>
  <td class=xl1515424>-1.0378</td>
  <td class=xl1515424>-0.4554</td>
  <td class=xl1515424>-0.8817</td>
  <td class=xl1515424>-1.1759</td>
  <td class=xl1515424>-0.1365</td>
  <td class=xl1515424>-0.2291</td>
  <td class=xl1515424>-0.4086</td>
  <td class=xl1515424>~</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
 </tr>
 <![endif]>
</table>

</div>

</body>

</html>

## DIT
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>
</head>

<body>

<table border=0 cellpadding=0 cellspacing=0 width=576 style='border-collapse:
 collapse;table-layout:fixed;width:432pt'>
 <col width=64 span=9 style='width:48pt'>
 <tr height=20 style='height:15.0pt'>
  <td class=xl1516558 width=64 style='width:48pt'>Att.<span
  style='display:none'>Type</span></td>  
  <td class=xl1516558 width=64 style='width:48pt'>Heteroge<span
  style='display:none'>neous</span></td>
  <td class=xl1516558 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousFE</span></td>
  <td class=xl1516558 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousLM</span></td>
  <td class=xl1516558 width=64 style='width:48pt'>IsolatedLC</td>
  <td class=xl1516558 width=64 style='width:48pt'>IsolatedR<span
  style='display:none'>B</span></td>
  <td class=xl1516558 width=64 style='width:48pt'>IsolatedFE</td>
  <td class=xl1516558 width=64 style='width:48pt'>IsolatedL<span
  style='display:none'>M</span></td>
  <td class=xl1516558 width=64 style='width:48pt'>Clean</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>Heterogeneous</td>
  <td class=x1516558>~</td>
  <td class=xl1516558>0.2601</td>
  <td class=xl1516558>0.1015</td>
  <td class=xl1516558>0.2355</td>
  <td class=xl1516558>0.0514</td>
  <td class=xl1516558>0.3264</td>
  <td class=xl1516558>0.0026</td>
  <td class=xl1516558>0.3822</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1516558>-0.2601</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>-0.2068</td>
  <td class=xl1516558>-0.0361</td>
  <td class=xl1516558>-0.2637</td>
  <td class=xl1516558>0.0168</td>
  <td class=xl1516558>-0.3048</td>
  <td class=xl1516558>0.0778</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1516558>-0.1015</td>
  <td class=xl1516558>0.2068</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>0.1764</td>
  <td class=xl1516558>-0.0692</td>
  <td class=xl1516558>0.2911</td>
  <td class=xl1516558>-0.1280</td>
  <td class=xl1516558>0.3612</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedLC</td>
  <td class=cl1516558>-0.2355</td>
  <td class=xl1516558>0.0361</td>
  <td class=xl1516558>-0.1764</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>-0.2368</td>
  <td class=xl1516558>0.0616</td>
  <td class=xl1516558>-0.2808</td>
  <td class=xl1516558>0.1254</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1516558>-0.0514</td>
  <td class=xl1516558>0.2637</td>
  <td class=xl1516558>0.0692</td>
  <td class=xl1516558>0.2368</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>0.3720</td>
  <td class=xl1516558>-0.0641</td>
  <td class=xl1516558>0.4417</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1516558>-0.3264</td>
  <td class=xl1516558>-0.0168</td>
  <td class=xl1516558>-0.2911</td>
  <td class=xl1516558>-0.0616</td>
  <td class=xl1516558>-0.3720</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>-0.4187</td>
  <td class=xl1516558>0.0787</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1516558>-0.0026</td>
  <td class=xl1516558>0.3048</td>
  <td class=xl1516558>0.1280</td>
  <td class=xl1516558>0.2808</td>
  <td class=xl1516558>0.0641</td>
  <td class=xl1516558>0.4187</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>0.4849</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>Clean</td>
  <td class=xl1516558>-0.3822</td>
  <td class=xl1516558>-0.0778</td>
  <td class=xl1516558>-0.3612</td>
  <td class=xl1516558>-0.1254</td>
  <td class=xl1516558>-0.4417</td>
  <td class=xl1516558>-0.0787</td>
  <td class=xl1516558>-0.4849</td>
  <td class=xl1516558>~</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
 </tr>
 <![endif]>
</table>

</div>

</body>

</html>

## RFC

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>
</head>

<body>

<table border=0 cellpadding=0 cellspacing=0 width=576 style='border-collapse:
 collapse;table-layout:fixed;width:432pt'>
 <col width=64 span=9 style='width:48pt'>
 <tr height=20 style='height:15.0pt'>
  <td class=xl1517341 width=64 style='width:48pt'>Agg.<span
  style='display:none'>Type</span></td>
  <td class=xl1517341 width=64 style='width:48pt'>Heteroge<span
  style='display:none'>neous</span></td>
  <td class=xl1517341 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousFE</span></td>
  <td class=xl1517341 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousLM</span></td>
  <td class=xl1517341 width=64 style='width:48pt'>IsolatedLC</td>
  <td class=xl1517341 width=64 style='width:48pt'>IsolatedR<span
  style='display:none'>B</span></td>
  <td class=xl1517341 width=64 style='width:48pt'>IsolatedFE</td>
  <td class=xl1517341 width=64 style='width:48pt'>IsolatedL<span
  style='display:none'>M</span></td>
  <td class=xl1517341 width=64 style='width:48pt'>Clean</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>Heterogeneous</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>0.7404</td>
  <td class=xl1517341>0.7053</td>
  <td class=xl1517341>-0.3457</td>
  <td class=xl6317341>1.2110</td>
  <td class=xl6317341>1.0673</td>
  <td class=xl1517341>0.8103</td>
  <td class=xl6317341>1.2547</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1517341>-0.7404</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.1408</td>
  <td class=xl1517341>-0.8859</td>
  <td class=xl1517341>0.6804</td>
  <td class=xl1517341>0.4405</td>
  <td class=xl1517341>0.0110</td>
  <td class=xl1517341>0.7545</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1517341>-0.7053</td>
  <td class=xl1517341>0.1408</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.8562</td>
  <td class=xl6317341>1.0879</td>
  <td class=xl1517341>0.7664</td>
  <td class=xl1517341>0.2058</td>
  <td class=xl6317341>1.1221</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1517341>0.3457</td>
  <td class=xl1517341>0.8859</td>
  <td class=xl1517341>0.8562</td>
  <td class=xl1517341>~</td>
  <td class=xl6317341>1.1796</td>
  <td class=xl6317341>1.0878</td>
  <td class=xl1517341>0.9223</td>
  <td class=xl6317341>1.2153</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1517341>-1.2110</td>
  <td class=xl1517341>-0.6804</td>
  <td class=xl1517341>-1.0879</td>
  <td class=xl1517341>-1.1796</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.3366</td>
  <td class=xl1517341>-0.9531</td>
  <td class=xl1517341>0.1613</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1517341>-1.0673</td>
  <td class=xl1517341>-0.4405</td>
  <td class=xl1517341>-0.7664</td>
  <td class=xl1517341>-1.0878</td>
  <td class=xl1517341>0.3366</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.6063</td>
  <td class=xl1517341>0.4548</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1517341>-0.8103</td>
  <td class=xl1517341>-0.0110</td>
  <td class=xl1517341>-0.2058</td>
  <td class=xl1517341>-0.9223</td>
  <td class=xl6317341>0.9531</td>
  <td class=xl1517341>0.6063</td>
  <td class=xl1517341>~</td>
  <td class=xl6317341>0.9967</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>Clean</td>
  <td class=xl1517341>-1.2547</td>
  <td class=xl1517341>-0.7545</td>
  <td class=xl1517341>-1.1221</td>
  <td class=xl1517341>-1.2153</td>
  <td class=xl1517341>-0.1613</td>
  <td class=xl1517341>-0.4548</td>
  <td class=xl1517341>-0.9967</td>
  <td class=xl1517341>~</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
 </tr>
 <![endif]>
</table>

</div>

</body>

</html>

## maxNest
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>
</head>

<body>

<table border=0 cellpadding=0 cellspacing=0 width=653 style='border-collapse:
 collapse;table-layout:fixed;width:490pt'>
 <col width=141 style='mso-width-source:userset;mso-width-alt:5156;width:106pt'>
 <col width=64 span=8 style='width:48pt'>
 <tr height=20 style='height:15.0pt'>
  <td class=xl1518230 width=64 style='width:48pt'>Agg.<span
  style='display:none'>Type</span></td>
  <td class=xl1518230 width=64 style='width:48pt'>Heteroge<span
  style='display:none'>neous</span></td>
  <td class=xl1518230 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousFE</span></td>
  <td class=xl1518230 width=64 style='width:48pt'>Homogen<span
  style='display:none'>eousLM</span></td>
  <td class=xl1518230 width=64 style='width:48pt'>IsolatedLC</td>
  <td class=xl1518230 width=64 style='width:48pt'>IsolatedR<span
  style='display:none'>B</span></td>
  <td class=xl1518230 width=64 style='width:48pt'>IsolatedFE</td>
  <td class=xl1518230 width=64 style='width:48pt'>IsolatedL<span
  style='display:none'>M</span></td>
  <td class=xl1518230 width=64 style='width:48pt'>Clean</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>Heterogeneous</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.0682</td>
  <td class=xl1518230>0.2201</td>
  <td class=xl1518230>0.2387</td>
  <td class=xl1518230>0.3045</td>
  <td class=xl1518230>0.1499</td>
  <td class=xl1518230>0.3270</td>
  <td class=xl1518230>0.1545</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1518230>-0.0682</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.1583</td>
  <td class=xl1518230>0.1775</td>
  <td class=xl1518230>0.2528</td>
  <td class=xl1518230>0.0863</td>
  <td class=xl1518230>0.2791</td>
  <td class=xl1518230>0.0853</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1518230>-0.2201</td>
  <td class=xl1518230>-0.1583</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.0130</td>
  <td class=xl1518230>0.1258</td>
  <td class=xl1518230>-0.0642</td>
  <td class=xl1518230>0.1705</td>
  <td class=xl1518230>-0.0959</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1518230>-0.2387</td>
  <td class=xl1518230>-0.1775</td>
  <td class=xl1518230>-0.0130</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.1490</td>
  <td class=xl1518230>-0.0789</td>
  <td class=xl1518230>0.2168</td>
  <td class=xl1518230>-0.1212</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1518230>-0.3045</td>
  <td class=xl1518230>-0.2528</td>
  <td class=xl1518230>-0.1258</td>
  <td class=xl1518230>-0.1490</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>-0.1586</td>
  <td class=xl1518230>0.0962</td>
  <td class=xl1518230>-0.2378</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1518230>-0.1499</td>
  <td class=xl1518230>-0.0863</td>
  <td class=xl1518230>0.0642</td>
  <td class=xl1518230>0.0789</td>
  <td class=xl1518230>0.1586</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.1871</td>
  <td class=xl1518230>-0.0131</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1518230>-0.3270</td>
  <td class=xl1518230>-0.2791</td>
  <td class=xl1518230>-0.1705</td>
  <td class=xl1518230>-0.2168</td>
  <td class=xl1518230>-0.0962</td>
  <td class=xl1518230>-0.1871</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>-0.2822</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>Clean</td>
  <td class=xl1518230>-0.1545</td>
  <td class=xl1518230>-0.0853</td>
  <td class=xl1518230>0.0959</td>
  <td class=xl1518230>0.1212</td>
  <td class=xl1518230>0.2378</td>
  <td class=xl1518230>0.0131</td>
  <td class=xl1518230>0.2822</td>
  <td class=xl1518230>~</td>
 </tr>
 <![if supportMisalignedColumns]>
 <tr height=0 style='display:none'>
  <td width=141 style='width:106pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
  <td width=64 style='width:48pt'></td>
 </tr>
 <![endif]>
</table>

</div>

</body>

</html>

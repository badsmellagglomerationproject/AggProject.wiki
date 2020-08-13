This wiki presents the online appendix for the work "On the Identification and Evaluation of Bad Smell Agglomerations".


# Ground Truth Selected Systems

The first column of the table presents the system name and its respective version. The second column presents its total number of lines of code, and third and fourth columns presents the number of classes of the system and the number of the methods of the system, respectively. The fifth column presents the domain that the system belong, according with the classification of Tempero et al. The last column presents the total number of Bad Smell found in the system.

![Systems Belonging to Ground Truth](https://github.com/badsmellagglomerationproject/AggProject/blob/master/sistemasCerto.PNG)

Ewan Tempero, Craig Anslow, Jens Dietrich, Ted Han, Jing Li, Markus Lumpe, Hayden Melton and James Noble 'Qualitas Corpus: A Curated Collection of Java Code for Empirical Studies' 2010 Asia Pacific Software Engineering Conference (APSEC2010), pp336–345, December 2010.

# Association Rules R Script
The R Script to generate the association rules can be downloaded [here](https://github.com/badsmellagglomerationproject/AggProject/blob/master/associationRulesGeneration.R)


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

This section is organized in the following way. First, the positive and negative differences are segragated. It is worth mentioning that for a pair of categories X and Y, the d value for the pair XY is the inverse of the value for the pair YX. 
For example, for the CBO metric, the pair Heterogeneous and Clean is 0.8383, and the pair Clean and Heterogeneous is 0.8383. 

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
  <td class=xl1513443>0.483</td>
  <td class=xl1513443>0.223</td>
  <td class=xl1513443>-0.313</td>
  <td class=xl1513443>0.743</td>
  <td class=xl1513443>0.758</td>
  <td class=xl1513443>0.294</td>
  <td class=xl1513443>0.838</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1513443>-0.483</td>
  <td class=xl1513443>~</td>
 <td class=xl1513443>-0.387</td>
  <td class=xl1513443>-0.775</td>
  <td class=xl1513443>0.196</td>
  <td class=xl1513443>0.223</td>
  <td class=xl1513443>-0.317</td>
  <td class=xl1513443>0.326</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1513443>-0.223</td>
  <td class=xl1513443>0.387</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>-0.571</td>
  <td class=xl1513443>0.881</td>
  <td class=xl1513443>0.887</td>
  <td class=xl1513443>0.106</td>
  <td class=xl6313443>1.014</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1513443>0.313</td>
  <td class=xl1513443>0.775</td>
  <td class=xl1513443>0.571</td>
  <td class=xl1513443>~</td>
  <td class=xl6313443>1.034</td>
  <td class=xl6313443>1.045</td>
  <td class=xl1513443>0.637</td>
  <td class=xl6313443>1.114</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1513443>-0.743</td>
  <td class=xl1513443>-0.196</td>
  <td class=xl1513443>-0.881</td>
  <td class=xl1513443>-1.034</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>0.056</td>
  <td class=xl1513443>-0.816</td>
  <td class=xl1513443>0.243</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1513443>-0.758</td>
  <td class=xl1513443>-0.223</td>
  <td class=xl1513443>-0.887</td>
  <td class=xl1513443>-1.045</td>
  <td class=xl1513443>-0.056</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>-0.822</td>
  <td class=xl1513443>0.176</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1513443>-0.294</td>
  <td class=xl1513443>0.317</td>
  <td class=xl1513443>-0.106</td>
  <td class=xl1513443>-0.637</td>
  <td class=xl1513443>0.816</td>
  <td class=xl1513443>0.822</td>
  <td class=xl1513443>~</td>
  <td class=xl1513443>0.958</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1513443 style='height:15.0pt'>Clean</td>
  <td class=xl1513443>-0.838</td>
  <td class=xl1513443>-0.326</td>
  <td class=xl1513443>-1.014</td>
  <td class=xl1513443>-1.114</td>
  <td class=xl1513443>-0.243</td>
  <td class=xl1513443>-0.176</td>
  <td class=xl1513443>-0.958</td>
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
  <td class=xl1515424>0.656</td>
  <td class=xl1515424>0.623</td>
  <td class=xl1515424>-0.396</td>
  <td class=xl6315424>1.096</td>
  <td class=xl6315424>1.024</td>
  <td class=xl1515424>0.905</td>
  <td class=xl6315424>1.117</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1515424>-0.656</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.149</td>
  <td class=xl1515424>-0.920</td>
  <td class=xl1515424>0.426</td>
  <td class=xl1515424>0.332</td>
  <td class=xl1515424>0.196</td>
  <td class=xl1515424>0.471</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1515424>-0.623</td>
  <td class=xl1515424>0.149</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>0.898</td>
  <td class=xl1515424>0.909</td>
  <td class=xl1515424>0.747</td>
  <td class=xl1515424>0.498</td>
  <td class=xl1515424>0.912</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1515424>0.396</td>
  <td class=xl1515424>0.920</td>
  <td class=xl1515424>0.898</td>
  <td class=xl1515424>~</td>
  <td class=xl6315424>1.221</td>
  <td class=xl6315424>1.173</td>
  <td class=xl6315424>1.094</td>
  <td class=xl6315424>1.240</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1515424>-1.096</td>
  <td class=xl1515424>-0.426</td>
  <td class=xl1515424>-0.909</td>
  <td class=xl1515424>-1.221</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.209</td>
  <td class=xl1515424>-0.393</td>
  <td class=xl1515424>0.135</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1515424>-1.024</td>
  <td class=xl1515424>-0.332</td>
  <td class=xl1515424>-0.747</td>
  <td class=xl1515424>-1.173</td>
  <td class=xl1515424>0.209</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>-0.220</td>
  <td class=xl1515424>0.296</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1515424>-0.905</td>
  <td class=xl1515424>-0.196</td>
  <td class=xl1515424>-0.498</td>
  <td class=xl1515424>-1.094</td>
  <td class=xl1515424>0.393</td>
  <td class=xl1515424>0.220</td>
  <td class=xl1515424>~</td>
  <td class=xl1515424>0.449</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1515424 style='height:15.0pt'>Clean</td>
  <td class=xl1515424>-1.117</td>
  <td class=xl1515424>-0.471</td>
  <td class=xl1515424>-0.912</td>
  <td class=xl1515424>-1.240</td>
  <td class=xl1515424>-0.135</td>
  <td class=xl1515424>-0.296</td>
  <td class=xl1515424>-0.449
</td>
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
  <td class=xl1516558>0.253</td>
  <td class=xl1516558>0.104</td>
  <td class=xl1516558>0.255</td>
  <td class=xl1516558>0.070</td>
  <td class=xl1516558>0.333</td>
  <td class=xl1516558>0.031</td>
  <td class=xl1516558>0.396</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1516558>-0.253</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>-0.200</td>
  <td class=xl1516558>-0.023</td>
  <td class=xl1516558>-0.240</td>
  <td class=xl1516558>0.030</td>
  <td class=xl1516558>-0.273</td>
  <td class=xl1516558>0.094</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1516558>-0.104</td>
  <td class=xl1516558>0.200</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>0.202</td>
  <td class=xl1516558>-0.049</td>
  <td class=xl1516558>0.306</td>
  <td class=xl1516558>-0.098</td>
  <td class=xl1516558>0.388</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedLC</td>
  <td class=cl1516558>-0.255</td>
  <td class=xl1516558>0.023</td>
  <td class=xl1516558>-0.202</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>-0.249</td>
  <td class=xl1516558>0.063</td>
  <td class=xl1516558>-0.286</td>
  <td class=xl1516558>0.136</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1516558>-0.070</td>
  <td class=xl1516558>0.240</td>
  <td class=xl1516558>0.049</td>
  <td class=xl1516558>0.249</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>0.365</td>
  <td class=xl1516558>-0.052</td>
  <td class=xl1516558>0.448</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1516558>-0.333</td>
  <td class=xl1516558>-0.030</td>
  <td class=xl1516558>-0.306</td>
  <td class=xl1516558>-0.063</td>
  <td class=xl1516558>-0.365</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>-0.403</td>
  <td class=xl1516558>0.085</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1516558>-0.031</td>
  <td class=xl1516558>0.273</td>
  <td class=xl1516558>0.098</td>
  <td class=xl1516558>0.286</td>
  <td class=xl1516558>0.052</td>
  <td class=xl1516558>0.403</td>
  <td class=xl1516558>~</td>
  <td class=xl1516558>0.484</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1516558 style='height:15.0pt'>Clean</td>
  <td class=xl1516558>-0.396</td>
  <td class=xl1516558>-0.094</td>
  <td class=xl1516558>-0.388</td>
  <td class=xl1516558>-0.136</td>
  <td class=xl1516558>-0.448</td>
  <td class=xl1516558>-0.085</td>
  <td class=xl1516558>-0.484</td>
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
  <td class=xl1517341>0.762</td>
  <td class=xl1517341>0.783</td>
  <td class=xl1517341>-0.299</td>
  <td class=xl6317341>1.259</td>
  <td class=xl6317341>1.091</td>
  <td class=xl1517341>0.840</td>
  <td class=xl6317341>1.302</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1517341>-0.762</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.075</td>
  <td class=xl1517341>-0.908</td>
  <td class=xl1517341>0.697</td>
  <td class=xl1517341>0.423</td>
  <td class=xl1517341>0.010</td>
  <td class=xl1517341>0.770</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1517341>-0.783</td>
  <td class=xl1517341>0.075</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.917</td>
  <td class=xl6317341>1.107</td>
  <td class=xl1517341>0.706</td>
  <td class=xl1517341>0.122</td>
  <td class=xl6317341>1.153</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1517341>0.299</td>
  <td class=xl1517341>0.908</td>
  <td class=xl1517341>0.917</td>
  <td class=xl1517341>~</td>
  <td class=xl6317341>1.256</td>
  <td class=xl6317341>1.137</td>
  <td class=xl1517341>0.957</td>
  <td class=xl6317341>1.292</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1517341>-1.259</td>
  <td class=xl1517341>-0.697</td>
  <td class=xl1517341>-1.107</td>
  <td class=xl1517341>-1.256</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>-0.397</td>
  <td class=xl1517341>-1.014</td>
  <td class=xl1517341>0.150</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1517341>-1.091</td>
  <td class=xl1517341>-0.422</td>
  <td class=xl1517341>-0.706</td>
  <td class=xl1517341>-1.137</td>
  <td class=xl1517341>0.397</td>
  <td class=xl1517341>~</td>
  <td class=xl1517341>0.602</td>
  <td class=xl1517341>0.508</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1517341>-0.840</td>
  <td class=xl1517341>-0.010</td>
  <td class=xl1517341>-0.122</td>
  <td class=xl1517341>-0.957</td>
  <td class=xl6317341>1.014</td>
  <td class=xl1517341>0.602</td>
  <td class=xl1517341>~</td>
  <td class=xl6317341>1.067</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1517341 style='height:15.0pt'>Clean</td>
  <td class=xl1517341>-1.302</td>
  <td class=xl1517341>-0.770</td>
  <td class=xl1517341>-1.153</td>
  <td class=xl1517341>-1.292</td>
  <td class=xl1517341>-0.150</td>
  <td class=xl1517341>-0.508</td>
  <td class=xl1517341>-1.067</td>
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
  <td class=xl1518230>0.081</td>
  <td class=xl1518230>0.254</td>
  <td class=xl1518230>-0.309</td>
  <td class=xl1518230>0.336</td>
  <td class=xl1518230>0.174</td>
  <td class=xl1518230>0.361</td>
  <td class=xl1518230>0.231</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>HomogeneousFE</td>
  <td class=xl1518230>-0.081</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.181</td>
  <td class=xl1518230>-0.387</td>
  <td class=xl1518230>0.273</td>
  <td class=xl1518230>0.098</td>
  <td class=xl1518230>0.303</td>
  <td class=xl1518230>0.153</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>HomogeneousLM</td>
  <td class=xl1518230>-0.254</td>
  <td class=xl1518230>-0.181</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>-0.540</td>
  <td class=xl1518230>0.123</td>
  <td class=xl1518230>-0.076</td>
  <td class=xl1518230>0.175</td>
  <td class=xl1518230>-0.050</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedLC</td>
  <td class=xl1518230>0.309</td>
  <td class=xl1518230>0.387</td>
  <td class=xl1518230>0.540</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.604</td>
  <td class=xl1518230>0.467</td>
  <td class=xl1518230>0.622</td>
  <td class=xl1518230>0.526</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedRB</td>
  <td class=xl1518230>-0.336</td>
  <td class=xl1518230>-0.273</td>
  <td class=xl1518230>-0.123</td>
  <td class=xl1518230>-0.604</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>-0.169</td>
  <td class=xl1518230>0.112</td>
  <td class=xl1518230>-0.21</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedFE</td>
  <td class=xl1518230>-0.174</td>
  <td class=xl1518230>-0.098</td>
  <td class=xl1518230>0.076</td>
  <td class=xl1518230>-0.467</td>
  <td class=xl1518230>0.169</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>0.202</td>
  <td class=xl1518230>0.041</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>IsolatedLM</td>
  <td class=xl1518230>-0.361</td>
  <td class=xl1518230>-0.303</td>
  <td class=xl1518230>-0.175</td>
  <td class=xl1518230>-0.622</td>
  <td class=xl1518230>-0.112</td>
  <td class=xl1518230>-0.202</td>
  <td class=xl1518230>~</td>
  <td class=xl1518230>-0.276</td>
 </tr>
 <tr height=20 style='height:15.0pt'>
  <td height=20 class=xl1518230 style='height:15.0pt'>Clean</td>
  <td class=xl1518230>-0.231</td>
  <td class=xl1518230>-0.153</td>
  <td class=xl1518230>0.050</td>
  <td class=xl1518230>-0.526</td>
  <td class=xl1518230>0.21</td>
  <td class=xl1518230>-0.041</td>
  <td class=xl1518230>0.276</td>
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
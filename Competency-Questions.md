# Table of contents

1. [UC1 Survey search based on latent variables](#orad9501f1)
2. [UC2 Question relations](#orad9501f2)
3. [UC3 Answers comparison](#orad9501f3)
4. [UC4 Finding users](#orad9501f4)

<a id="orad9501f1"></a>
# UC1 Survey search based on latent variables

1. Competency questions
<table id="org26c43db" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
	<colgroup>
		<col class="org-left" />
		<col class="org-left" />
		<col class="org-left" />
	</colgroup>
	<thead>
		<tr>
			<th scope="col" class="org-left"></th>
			<th scope="col" class="org-left">Competency Questions</th>
    		<th scope="col" class="org-left">Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td scope="col" class="org-left">A</td>
			<td class="org-left">What are the surveys addressing a given latent variable?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>
		<tr>
			<td scope="col" class="org-left">B</td>
			<td class="org-left">What are the types of the questions found (scale, multiple-choice…) in a survey?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>
		<tr>
			<td scope="col" class="org-left">C</td>
			<td class="org-left">What are the other latent variables investigated together with the one the researcher is interested in?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>
		<tr>
			<td scope="col" class="org-left">D</td>
			<td class="org-left">What are the questions (or observable variables) related with the latent variable the researcher is interested in?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>		
	</tbody>
</table>

2. Ontology elements
- LatentVariable
- ObservableVariable
- SurveyProcedure
- Question

<a id="orad9501f2"></a>
# UC2 Question relations

1. Competency questions
<table id="org26c43db" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
	<colgroup>
		<col class="org-left" />
		<col class="org-left" />
		<col class="org-left" />
	</colgroup>
	<thead>
		<tr>
			<th scope="col" class="org-left"></th>
			<th scope="col" class="org-left">Competency Questions</th>
    		<th scope="col" class="org-left">Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td class="org-left">A</td>
			<td class="org-left">The number of users who gave the same answers for each pair of possible closed answers</td>
    		<td class="org-left">&#xa0;</td>
		</tr>	
		<tr>
			<td class="org-left">B</td>
			<td class="org-left">For each user get the mean value of every latent variable</td>
    		<td class="org-left">&#xa0;</td>
		</tr>	
	</tbody>
</table>

2. Ontology elements
- LatentVariable
- ObservableVariable
- ClosedAnswer
- Participant

<a id="orad9501f3"></a>
# UC3 Answers comparison

1. Competency questions
<table id="org26c43db" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
	<colgroup>
		<col class="org-left" />
		<col class="org-left" />
		<col class="org-left" />
	</colgroup>
	<thead>
		<tr>
			<th scope="col" class="org-left"></th>
			<th scope="col" class="org-left">Competency Questions</th>
    		<th scope="col" class="org-left">Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td class="org-left">A</td>
			<td class="org-left">For a multiple-choice question, what is the most answered value?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>
		<tr>
			<td class="org-left">B</td>
			<td class="org-left">For a scale question, what is the answer average value?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>	
	</tbody>
</table>

2. Ontology elements
- Question
- LatentVariable
- ObservableVariable
- Answer
- ClosedAnswer
- CompletedQuestion

<a id="orad9501f4"></a>
# UC4 Finding users

1. Competency questions
<table id="org26c43db" border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">
	<colgroup>
		<col class="org-left" />
		<col class="org-left" />
		<col class="org-left" />
	</colgroup>
	<thead>
		<tr>
			<th scope="col" class="org-left"></th>
			<th scope="col" class="org-left">Competency Questions</th>
    		<th scope="col" class="org-left">Comments</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td class="org-left">A</td>
			<td class="org-left">Is there a prevalence of male or female who gave the same answer to this question?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>
		<tr>
			<td class="org-left">B</td>
			<td class="org-left">What is the age range?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>
		<tr>
			<td class="org-left">C</td>
			<td class="org-left">What is the region of the people?</td>
    		<td class="org-left">&#xa0;</td>
		</tr>		
	</tbody>
</table>

2. Ontology elements
- Participant
- Question
- LatentVariable
- ObservableVariable
- Answer
- CompletedQuestion

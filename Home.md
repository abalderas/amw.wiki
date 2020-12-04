# Introduction
Wikis are common systems to support collaborative learning experiences. When the number of students and the amount of information stored in a wiki system increases, assessing each student’s work is difficult. Wikis keep a registry with differences between consecutive revisions of wiki articles that can be used for learning assessment. This information can be computed over the wiki lifetime in order to obtain quantitative evidence of students' activity. It can also be used to compile students’ assessments from their contributions, under the hypothesis that students’ own assessment support measuring as well as improve their critical abilities.

**AssessMediaWiki **is an open-source web application that, connected to a MediaWiki installation, supports for hetero, self and peer to peer assessment procedures, whilst keeps track of compiled assessment data. Thus supervisors can obtain reports to help assessing students.

Although there are lots of extensions to the MediaWiki system, we have found no one that could assess single wiki contributions. Most of the approaches simply offer different ways to assess a certain version of a wiki page (usually the last -actual- revision), being not suitable for our purpose. So, in order to assess the quality of the contributions, we have created AssessMediaWiki.

AssessMediaWiki implements two different user roles: lecturer and student. Students can choose several options: assess a revision, check his revisions evaluated and have a look at the revisions he has evaluated. Lecturer has another view in the application with more options, such as modifying program settings or checking students’ assessments.

This work has been partly funded by Proyectos of Innovación Docente programme of the [University of Cádiz](www.uca.es), "**La Heteroevaluación como Apoyo a la Sostenibilidad en Evaluaciones Complejas de Trabajos Colaborativos en Wikis**" project (PI2_12_029). It was awarded as the Second Most Innovative Educational Project that finished in 2011/12 academic year.

## References
The work in AssessMediaWiki has been presented in the [SPDECE 2012 congress](http://rua.ua.es/dspace/handle/10045/35611), held in Alicante, Spain on June 13th to 15th, through the paper "[Qualitative assessment of wiki-based learning processes](http://rua.ua.es/dspace/handle/10045/35611)". It can be referenced as:

`@inproceedings{Balderas:2012,`
    `author = {Antonio Balderas and Manuel Palomo-Duarte and Juan Manuel Dodero and Iván Ruiz Rube},`
    `title = {Qualitative assessment of wiki-based learning processes},`
    `booktitle = {Proceedings of SPDECE-2012. Ninth multidisciplinary symposium on the design `
                 `and evaluation of digital content for education},`
    `pages     = {161-172},`
    `year = {2012},`
`}`

## Related software
The data stored in AssessMediaWiki database can be handled and combined with information from the wiki database using Clever Figures 4 MediaWiki.

# Access to the application
Given AssessMediaWiki is an open-source project, all the development has been carried out using an open-source code repository, particularly the RedIRIS Community Open Knowledge Forge.

You can access all the code and download the app through the project's official repository URL:

https://github.com/abalderas/amw

# Screenshots
![Login windows](https://abalderico.files.wordpress.com/2020/12/amw_login.png)
![Main Window](https://abalderico.files.wordpress.com/2020/12/amw_assess.png)
![List of revisions](https://abalderico.files.wordpress.com/2020/12/amw_revisions.png)
![List of evaluation criteria](https://abalderico.files.wordpress.com/2020/12/amw_criteria.png)
![Assessment information and replies](https://abalderico.files.wordpress.com/2020/12/amw_detail.png)
# Incorporating User Feedback in Open Data Quality Models

## Abstract

User feedback is critical to improving the quality of open data. However, informal methods of collecting user feedback make it difficult to translate reported data quality issues into formal design requirements.  Drawing on  user comments collected from Data.Gov - an open data portal providing access to thousands of datasets published by city, state, and federal government agencies in the USA – we inductively develop a classification of reported data quality issues.. We then map classified topics to emerging standards, such as the W#C’s ‘Data Quality Vocabulary’ and suggest ways in which our classification can be used by requirements engineers to improve the design of open data portals and the curation of open data collections. 

## Introduction 

Over the last decade open data initiatives have demonstrably increased access to public sector information (Davies, 2010); are shown to correlate strongly with more efficient and impactful basic science research (Piwowar and Vision, 2013); and, can act as a driver of private sector innovation in critical areas of our economy such as healthcare and renewable energy (Chan, 2013). Yet, many previous studies have shown that open data remains difficult for lay users to discover (Chun et al., 2010), access (Janssen et al., 2012), and interpret (Braunschweig et al, 2012). Some barriers to the meaningful use of open data include poor metadata quality (), insufficient provenance information (), the effective design of data portals that match data producers with data consumers (). Collectively, these barriers to use can be described as a function of the overall quality of open data (Martin, Rosario, & Perez, 2016).

In the following paper we do not seek to define “data quality” in a broad sense – as this is a rather relative phenomena (for an extended discussion of this point, see ). Instead we want to better understand how user feedback can be systematically gathered and analyzed in order to improve the quality of open data. Formally stated our research question asks simply: What do users report as an issue with data quality on Data.Gov? And, how can this feedback best classified to improve requirements engineering for data portals?

 

## Research Design

The research design presented here builds off of an existing literature into modeling user feedback in software engineering. Notably, manual  classification methods have been used to improve requirements engineering for mobile application development (Ceraño ad Winbladh, 2013). Our work similarly attempts to inductively build a classification scheme for quality issues reported on data.gov, and then manually classify a subset of these issues. 
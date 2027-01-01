# Electoral Democracy Index - Data package

This data package contains the data that powers the chart ["Electoral Democracy Index"](https://ourworldindata.org/grapher/electoral-democracy-index?v=1&csvType=full&useColumnShortNames=false) on the Our World in Data website.

### Active Filters

A filtered subset of the full data was downloaded. The following filters were applied:

## CSV structure

Each row is an observation for an entity (usually a country or region) at a timepoint.

- "Entity" — the name of the entity, e.g. "United States".
- "Code" — our internal entity code. For most countries this is the [ISO alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) code, e.g. "USA"; historical and other non-standard entities get a custom code.
- "Year" or "Day" — the timepoint. Annual data has a "Year" column holding an integer year; otherwise a "Day" column holds a date string in the form "YYYY-MM-DD".
- Every remaining column is a data column, each one a time series. Downloaded with the "full data" option each corresponds to one time series below; with "only selected data visible in the chart" they are transformed depending on the chart type, so the correspondence may be less direct.


## Metadata.json structure

The .metadata.json file contains metadata about the data package. The "charts" key contains information to recreate the chart, like the title, subtitle etc. The "columns" key contains information about each of the columns in the csv, like the unit, timespan covered, citation for the data etc.

## How we process data at Our World in Data

Our World in Data is almost never the original producer of the data - almost all of the data we use has been compiled by others. If you want to re-use data, it is your responsibility to ensure that you adhere to the sources' license and to credit them correctly. Please note that a single time series may have more than one source - e.g. when we stitch together data from different time periods by different producers or when we calculate per capita metrics using population data from a second source.

Preparing this data involves several processing steps. Depending on the data, this can include standardizing country names and world region definitions, converting units, calculating derived indicators such as per capita measures, as well as adding or adapting metadata such as the name or the description given to an indicator.
[Read about our data pipeline](https://docs.owid.io/projects/etl/).

## Detailed information about each time series


### Electoral democracy index – V-Dem
Central estimate of the extent to which political leaders are elected under comprehensive suffrage in free and fair elections, and freedoms of association and expression are guaranteed.
Last updated: March 17, 2026  
Next expected update: March 2027  
Date range: 1789–2025  
Source: V-Dem (2026) – processed by Our World in Data  

#### How to cite this data

V-Dem (2026) – processed by Our World in Data

#### What you should know about this data
- This index, produced by Varieties of Democracy (V-Dem), is useful if you are interested in big and small differences in democracy, want scores for almost all countries, and prefer a narrow understanding of democracy. For data that focuses on big differences in political systems or has a broad understanding of democracy, other sources will be more useful. You can explore these alternatives in our [Key Democracy Charts](https://ourworldindata.org/democracy#all-charts) and [Democracy Data Explorer](https://ourworldindata.org/grapher/democracy?country=ARG~AUS~BWA~CHN~OWID_WRL&dataset=vdem&metric=electoral_democracy&sub_metric=main_index).
- It takes a narrow view of democracy by focusing on electoral political institutions: broad voting rights and free, fair, and meaningful elections.
- The index is based mainly on assessments by V-Dem’s country experts. It also uses some factual information coded by its own researchers.
- It is made up of five sub-indices: [elected officials](https://ourworldindata.org/grapher/elected-political-leaders-index), [free and fair elections](https://ourworldindata.org/grapher/free-and-fair-elections-index), [freedom of expression](https://ourworldindata.org/grapher/freedom-of-expression-index), [freedom of association](https://ourworldindata.org/grapher/freedom-of-association-index), and the [share of adult citizens who have the right to vote](https://ourworldindata.org/grapher/suffrage).
- V-Dem covers many more countries since 1900, which affects regional averages.
- We provide two kinds of regional averages: **country averages** and **population-weighted averages**. Country averages weigh each country equally and give a sense of how the typical country is doing. Population-weighted averages weigh countries with larger populations more and therefore better reflect the average person’s experience. These population-weighted averages use our [long-term population estimates](https://ourworldindata.org/population-sources). From 2024 onward, these population estimates are projections released by the UN.

#### How this data is described by its producers
Question: To what extent is the ideal of electoral democracy in its fullest sense achieved?
Clarification: The electoral principle of democracy seeks to embody the core value of making rulers responsive to citizens, achieved through electoral competition for the electorate's approval under circumstances when suffrage is extensive; political and civil society organizations can operate freely; elections are clean and not marred by fraud or systematic irregularities; and elections affect the composition of the chief executive of the country. In between elections, there is freedom of expression and an independent media capable of presenting alternative views on matters of political relevance. In the V-Dem conceptual scheme, electoral democracy is understood as an essential element of any other conception of representative democracy — liberal, participatory, deliberative, egalitarian, or some other.

Scale: Interval, from low to high (0-1).

V-Dem indicator name: `v2x_polyarchy`

#### Notes on our processing step for this indicator
### Region aggregates
The default regional aggregates (including values for the World) are averages of the country values. We only estimate an average for a region and year when at least two-thirds of the region’s countries in the data that year have a value for the indicator, and at least five do. V-Dem covers few colonies before 1900, so we also require at least a third of the region’s countries in the 1900 data to be in the data that year. Otherwise, an average could rest on the few independent states of the time.

In addition, regional aggregates with names like “Region (population-weighted)” (including values for World) are averages of the country values weighted by population, counting only the countries with data. We use Our World in Data’s population data, which combines several sources ([learn more](https://ourworldindata.org/population-sources)). These averages are only estimated when the countries with data are home to at least two-thirds of the region’s population in that year.
Population estimates from 2024 onward are projections released by the UN.

### Data imputation
We expand the years covered by V-Dem further: To expand the time coverage of today’s countries and include more of the period when they were still non-sovereign territories, we identified the historical entity they were a part of and used that regime’s data whenever available

For example, V-Dem only provides regime data since Bangladesh’s independence in 1971. There is, however, regime data for Pakistan and the colony of India, both of which the current territory of Bangladesh was a part. We, therefore, use the regime data of Pakistan for Bangladesh from 1947 to 1970, and the regime data of India from 1789 to 1946. We did so for all countries with a past or current population of more than 1 million.

For more details on the imputation methodology and which countries are affected, refer to [this file](https://github.com/owid/etl/blob/master/etl/steps/data/garden/democracy/2026-03-17/vdem/vdem.countries_impute.yml).


### World region according to OWID
Regions defined by Our World in Data, which are used in OWID charts and maps.
Last updated: January 1, 2023  
Year: 2023  
Source: Our World in Data  

#### How to cite this data

Our World in Data


## Sources

These are the sources behind the data in this package. Each time series above names the ones it draws on in its citation.

### V-Dem – Democracy report

The Varieties of Democracy (V-Dem) project publishes data and research on democracy and human rights.

It acknowledges that democracy can be characterized differently and measures electoral, liberal, participatory, deliberative, and egalitarian characterizations of democracy.

The project relies on evaluations by more than 4,000 country experts and supplementary work by its researchers to assess political institutions and the protection of rights.

The project is managed by the V-Dem Institute, based at the University of Gothenburg in Sweden.

This snapshot contains all 531 V-Dem indicators and 251 indices + 62 other indicators from other data sources.

For more information, please refer to https://www.v-dem.net/data/the-v-dem-dataset/

Producer: V-Dem  
Published: 2026-03-17  
Retrieved on: 2026-03-17  
Retrieved from: https://v-dem.net/data/the-v-dem-dataset/  
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)  

Citation: Coppedge, Michael, John Gerring, Carl Henrik Knutsen, Staffan I. Lindberg, Jan Teorell, David Altman, Fabio Angiolillo, Michael Bernhard, Agnes Cornell, M. Steven Fish, Linnea Fox, Lisa Gastaldi, Haakon Gjerløw, Adam Glynn, Ana Good God, Allen Hicken, Katrin Kinzelbach, Joshua Krusell, Kyle L. Marquardt, Kelly McMann, Valeriya Mechkova, Juraj Medzihorsky, Anja Neundorf, Pamela Paxton, Daniel Pemstein, Josefine Pernes, Johannes von Römer, Brigitte Seim, Rachel Sigman, Svend-Erik Skaaning, Jeffrey Staton, Aksel Sundström, Marcus Tannenberg, Eitan Tzelgov, Yi-ting Wang, Tore Wig, Steven Wilson and Daniel Ziblatt. 2026. "V-Dem [Country-Year/Country-Date] Dataset v16" Varieties of Democracy (V-Dem) Project. https://doi.org/10.23696/vdemds26.

Pemstein, Daniel, Kyle L. Marquardt, Eitan Tzelgov, Yi-ting Wang, Juraj Medzihorsky, Joshua Krusell, Farhad Miri, and Johannes von Römer. 2026. "The V-Dem Measurement Model: Latent Variable Analysis for Cross-National and Cross-Temporal Expert-Coded Data". V-Dem Working Paper No. 21. 11th edition. University of Gothenburg: Varieties of Democracy Institute.;

Teorell et al. (2019), 'Measuring Polyarchy Across the Globe, 1900-2017', Studies in Comparative International Development 54(1), 71-95.

### Our World in Data – Regions

Producer: Our World in Data  

    
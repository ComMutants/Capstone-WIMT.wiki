This document include all possible sources used during this project:

## WIMT:

### 1. https://play.google.com/store/apps/details?id=mx.mirumbo.rumbo
WIMT app for Mexico City.
USAGE: Deeper understanding on the way that WIMT uses its data.

### 2. https://mytransport.medium.com
Blog of WIMT. Some articles on their previous works are included.
USAGE: -

### 3. https://github.com/WhereIsMyTransport
Github of WIMT. Some public repos are shared.
USAGE: -

### 4. https://developer.whereismytransport.com
Developer website of WIMT.
USAGE: -

## NLP:

### 1. https://medium.com/dair-ai/beto-spanish-bert-420e4860d2c6
### https://github.com/dccuchile/beto

Implementation of BERT in Spanish (BETO), giving access to the downloads of the cased and uncased versions.
USAGE: Pivotal if we decide for BETO as our model.

### 2. https://blog.google/products/search/search-language-understanding-bert/
Small explanation on BERT as a model for NLP.
USAGE: Necessary for understanding BERT.

### 3. https://github.com/huggingface/transformers
Huggingface Transformers Library, which include many tutorial videos for BART, BETO, and other NLP models.
USAGE: A must for understanding NLP methods.

### 4. https://users.dcc.uchile.cl/~jperez/papers/pml4dc2020.pdf
Official scientific paper on BERT vs BETO comparison.
USAGE: For deeper knowledge on how BETO is build.

### 5. https://www.youtube.com/watch?v=mvh7DV84mr4
Sentimental analysis video tutorial using BERT (1h 30 min in Spanish)

### 6. https://huggingface.co/mrm8488/bert2bert_shared-spanish-finetuned-paws-x-paraphrasing?text=El+pionero+suizo+John+Sutter+%281803-1880%29+llegó+a+Alta+California+con+otros+colonos+euroamericanos+en+agosto+de+1839.
Model for paraphrasing in Spanish.
USAGE: For solving P1.

### 7. https://huggingface.co/mrm8488/bert2bert_shared-spanish-finetuned-summarization?text=
BETO for text summarisation.
USAGE: Maybe

### 8. https://huggingface.co/mrm8488/bert-spanish-cased-finetuned-ner?text=Me+llamo+Wolfgang+y+vivo+en+Berlin
BETO for tokenization
USAGE: For detecting names and places.

## Mexican sources:

### 1. https://www.inegi.org.mx/datos/
Website of the National Statistics Institute in Mexico. Regarding transport, includes volume of passengers, number of vehicles, and so on. USAGE: Actually none.

### 2. https://www.metrobus.cdmx.gob.mx/ServicioMB
Website of Metrobus, including actual incidents and planned works.
USAGE: Actually none.

### 3. http://mexico.itdp.org/wp-content/uploads/Transporte-PuÌ%C2%81blico-Masivo-en-la-Zona-Metropolitana-del-Valle-de-MeÌ%C2%81xico-Proyecciones-de-demanda-y-soluciones-al-2024.pdf
In-depth study on the actual state and prognosis on Mexico/Mexico D.F.
Usage: There seems to be proper data that could be used for some projects, but would require work.

## P1: Message's tone more appealing:

### 1. https://www.informador.mx/mexico/Metro-CDMX-Lluvia-desata-cascada-en-tunel-de-linea-cinco-20210703-0038.html
Example of an article from El Informador. A way of making people more interested on looking at the app would be using videos.
USAGE: For reference.

### 2. https://ai-writer.com
Machine learning article writer.
USAGE: Not at the moment.

### 3. https://clevertap.com/blog/push-notification-best-practices/
### https://savvyapps.com/blog/push-notification-increase-engagement
How to make push up notification more interesting to read.
USAGE: Getting inspiration for increasing the rate of opened messages.

## P2 Alert importance classification:

### 1. https://rde.inegi.org.mx/index.php/2012/09/10/sistemas-de-transporte-en-mexico-un-analisis-de-centralidad-en-teoria-de-redes/
Analysis of the road/air/metro network on Mexico, done by INEGI. The complexity and importance of the different nodes/areas is analysed.
USAGE: It may be pivotal on alert forecasting, as it may indicate which areas may imply a huge affection on the network in case of incidents.

### 2. https://twitter.com/trafico889?ref_src=twsrc%5Egoogle%7Ctwcamp%5Eserp%7Ctwgr%5Eauthor
Twitter of Radio Trafico Total, informing about the state of transport, updated every 15 minutes.
USAGE: Potential way of linking the affection on the traffic network.

## P3 Alert forecast:

### 1. http://clicom-mex.cicese.mx
Database of meteorological information for Mexico. It is possible to prepare it in .csv format.
USAGE: For attempting on linking meteorological information with alert forecast.

### 2. https://www.101viajes.com/ciudad-mexico/festivales-fiestas-ciudad-mexico

National festivities and events on Mexico.

USAGE: There may be a relation between certain festivities and public transportation alerts.

### 3. https://www.eluniversal.com.mx/tag/manifestaciones-hoy-cdmx
Article compilation on demonstrations on Mexico.
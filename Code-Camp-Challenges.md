Die Code-Camp Challenges lassen sich grob in drei Kategorien unterscheiden. Die Schwierigkeitsgrade beziehen sich auf deine Vorkenntnisse in Machine Learning:	

* Mit existierenden A.I. Services Produkte designen und umsetzen (**easy**)

* Eigene A.I. Modelle für "echte" Probleme designen & trainieren (**hard**)

* Mittels 	ausgewählter Tutorials einen Einblick in die Welt von Machine-Learning & Deep Learning bekommen (**easy** bis **medium**)

## Mit existierenden A.I. Services Produkte designen und umsetzen

#### Liveness Detection mittels Face-Recognition

*Ziel*: Mittels Face-Recognition API’s erkennen, ob es sich bei einem Bild des Kunden um eine "echte" Person handelt. Dazu kann z.B. ein simples Challenge-Response-Protokoll verwendet werden, in dem ein Benutzer zu spezifischen Posen/Emotionen aufgefordert wird (“Bitte Kopf nach links drehen”, “bitte lachen”, etc.).

Mittels Face-Recognition (bzw. Features wie "*emotion*" und “*headPose*”) soll danach geprüft werden, ob der Benutzer die Challenge erfüllt hat.

Als Erweiterung weitere Sicherheitsprüfungen (z.B. Texture-Detection) hinzufügen

*Background*: Liveness Detection ist ein zentraler Bestandteil der automatisierten Online Identification. Alternative Technologien wären z.B. Eye tracking, texture detection.

*Links*:	
* [https://www.bioid.com/liveness-detection](https://www.bioid.com/liveness-detection) 
* [https://azure.microsoft.com/en-us/services/cognitive-services/face](https://azure.microsoft.com/en-us/services/cognitive-services/face) 
* [https://aws.amazon.com/rekognition](https://aws.amazon.com/rekognition) 

#### Face Comparison zwischen Pass/ID und Selfie

*Ziel*: Automatisiert erkennen, ob das Portrait-Bild auf einem Pass/ID mit einem Selfie des Benutzers übereinstimmt. Aufbau eines simplen Clients (Web/Mobile). Weiter gilt es abzuklären, wie resistent diese Lösung gegenüber Täuschungsversuchen ist und wie sensibel die Lösung auf Veränderungen im Gesicht (Bart/Brille) reagiert.

*Background*: Face Comparison ist ein zentraler Bestandteil der automatisierten Online

Identification.

*Links*:	
* [https://azure.microsoft.com/en-us/services/cognitive-services/face/](https://azure.microsoft.com/en-us/services/cognitive-services/face/) 
* [https://aws.amazon.com/rekognition/](https://aws.amazon.com/rekognition/)  (Für Face Comparison)

#### Lässt sich die Channel-Suite in Zukunft mit Voice bedienen?

*Ziel*: Module der Channel-Suite (z.B. Appointment-Finder) mittels Voice bedienen. Simple Klassifizierung von Voice-Input auf ein bestimmtes Set an Aktionen eines Channel-Suite Moduls (z.B. Appointment-Finder).

*Background*: Voice-Assistents wie Google Assistant, Alexa, etc. sind auf dem Vormarsch. Wie gut lassen sich diese User Interfaces mit der Channel-Suite vereinbaren?

*Links*: 	
* [https://cloud.google.com/speech-to-text/](https://cloud.google.com/speech-to-text/) 
* [https://azure.microsoft.com/en-us/services/cognitive-services/speech/](https://azure.microsoft.com/en-us/services/cognitive-services/speech/) 
* [https://aws.amazon.com/transcribe/](https://aws.amazon.com/transcribe/) 

#### Wie brauchbar sind Speech-to-Text API’s in Deutsch/Schweizerdeutsch?

*Ziel*: Wie mature sind heutige Speech-to-Text API’s im Hinblick auf Deutsch/Schweizerdeutsch? Sind Produkte damit bereits realistisch? Existieren bereits trainierte, spezifische Modelle für den Schweizer Sprachraum? Kleine Demo-Applikation mit verschiedenen Anbietern.

*Background*: Für das automatisierte Onboarding eines Kunden ist ein audiovisueller Teil notwendig. Dabei muss ein Kunde z.B. seinen Namen oder seine Adresse aussprechen. Ist Speech-to-Text bereits ready für schweizer Namen/Adressen?

*Links*: 	
* [https://cloud.google.com/speech-to-text/](https://cloud.google.com/speech-to-text/) 
* [https://azure.microsoft.com/en-us/services/cognitive-services/speech/](https://azure.microsoft.com/en-us/services/cognitive-services/speech/) 
* [https://aws.amazon.com/transcribe/](https://aws.amazon.com/transcribe/) 
* [https://www.youtube.com/watch?v=qaqEOR8jGOA&t=](https://www.youtube.com/watch?v=qaqEOR8jGOA&t=) 
* [https://spitch.ch/de](https://spitch.ch/de) 

## Eigene A.I. Modelle für "echte" Probleme designen & trainieren

#### Art at Work 2.0 - Kunst generieren mit A.I.

*Background*: In den letzten zwei Jahren wurden im Bereich Machine Learning diverse "Generative"-Technologien entwickelt. Mit genügend Trainingsdaten lassen sich damit beliebige Daten generieren - von Voice über Video bis hin zu Musik und Kunst. Die Auswirkungen solcher Technologien auf unsere Gesellschaft (Stichwort “Fake-News”) ist immens und heute nur schwer abschätzbar.

*Ziel*: In Anlehnung zum Art at Work generiert ti&m innovativ Kunst mit A.I. Ein spannender Ansatz ist der Style Transfer mit Hilfe eines GAN’s.

*Technologie*: Generative-Approaches (GAN, CycleGAN),

*Links*: 	
* [https://towardsdatascience.com/gangogh-creating-art-with-gans-8d087d8f74a1](https://towardsdatascience.com/gangogh-creating-art-with-gans-8d087d8f74a1) 
* [https://github.com/junyanz/CycleGAN](https://github.com/junyanz/CycleGAN) 

#### Fake passport detection anhand von Schriftarten/Fonts

*Background*: Das Erkennen von gefälschten Dokumenten ist ein zentraler Bestandteil jeder digitalen Identification. Überklebte Passfotos, mit Photoshop gefälschte Namen bis hin zu komplexen Replikaten – die Liste von möglichen Angriffsvektoren ist so lang wie moderne Dokumente komplex sind. Während einige Sicherheitsfeatures auf Bildern nur schwer erkennbar sind (e.g. Hologramme, Kippeffekte) können andere durchaus validiert werden (z.B. Schriftarten, Schattierungen).

*Ziel*: Gefälschte Dokumente anhand von Schriftarten/Fonts erkennen. ID-Dokumente setzen bewusst sehr spezifische Fonts ein, die nur schwer nachahmbar sind. Aufbau einer geeigneten ML-Pipeline, die auch der hohen Privacy-Anforderung solcher Dokumente entspricht.

*Technologie*: Convolutional Neural Networks (CNN), Transfer-Learning, Auto-Encoder

*Links*:
* [http://cs231n.github.io/convolutional-networks/](http://cs231n.github.io/convolutional-networks/) 
* [https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/](https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/) 
* [https://machinelearningmastery.com/transfer-learning-for-deep-learning/](https://machinelearningmastery.com/transfer-learning-for-deep-learning/),
* [https://www.quora.com/How-do-I-know-if-a-passport-is-fake-from-a-photo-of-the-page](https://www.quora.com/How-do-I-know-if-a-passport-is-fake-from-a-photo-of-the-page)

#### Fake passport detection anhand von Hologrammen/Kippeffekten

*Background*: Das Erkennen von gefälschten Dokumenten ist ein zentraler Bestandteil jeder digitalen Identification. Überklebte Passfotos, mit Photoshop gefälschte Namen bis hin zu komplexen Replikaten – die Liste von möglichen Angriffsvektoren ist so lang wie moderne Dokumente komplex sind. Der "holy grail" dieser Merkmale sind Hologramme und Kippeffekte - von Menschen leicht zu erkennen und doch sehr schwierig zu fälschen.

*Ziel*: Validierung einer Schweizer ID anhand des "Diamant"-Kippeffekts. Aufnahme von mehreren Bildern basierend auf der Position/Lage des Smartphones. Training eines Modells das nicht nur die visuelle Darstellung (mittels CNN) sondern auch die zeitliche Reihenfolge der einzelnen Frames (mittels RNN) berücksichtigt.

*Technologie*: Recurrent Neural Networks (RNN), Convolutional Neural Networks (CNN), Transfer-Learning, Mobile Development (Android/iOS)

*Links*:
* [https://regulaforensics.com/en/pressroom/news/sixty-seven-years-of-passport-design-features-the-evolution-of-the-federal-german-passport/](https://regulaforensics.com/en/pressroom/news/sixty-seven-years-of-passport-design-features-the-evolution-of-the-federal-german-passport/)
* [https://www.consilium.europa.eu/prado/de/CHE-BO-01003/image-132217.html](https://www.consilium.europa.eu/prado/de/CHE-BO-01003/image-132217.html) 
* [http://cs231n.github.io/convolutional-networks/](http://cs231n.github.io/convolutional-networks/) [https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/](https://ujjwalkarn.me/2016/08/11/intuitive-explanation-convnets/) 
* [https://machinelearningmastery.com/transfer-learning-for-deep-learning/](https://machinelearningmastery.com/transfer-learning-for-deep-learning/) 

#### UI-Testing Bot

*Background*: Das end-to-end-Testing von User Interfaces wird erfahrungsgemäss trotz seiner Wichtigkeit oft vernachlässigt. Grund dafür ist meist der hohe Aufwand beim Erstellen und Warten solcher Tests. Was aber wenn nun ein Bot/Agent automatisiert eine Web-App testen würde? Wenn z.B. die simple Information "Überweise X CHF von Konto A nach B" ausreichen würde, um eine E-Banking Applikation zu testen?

*Ziel*: Reinforcement Learning, die wohl "reinste" Form der A.I., macht es möglich, eine Agent-Policy für ein bestimmtes Environment (in unserem Fall z.B. eine E-Banking Web-App) zu trainieren. Ziel dieses Projekts wäre der Aufbau einer simplen RL-Architektur (z.B. Learning mit Monte Carlo Sampling) mit dem Browser und einer Dummy-WebApp als Environment.

*Technologie*: Reinforcement Learning, Monte Carlo Sampling , Temporal difference learning, Deep Q-Learning

*Links*: 
* [https://becominghuman.ai/lets-build-an-atari-ai-part-0-intro-to-rl-9b2c5336e0ec](https://becominghuman.ai/lets-build-an-atari-ai-part-0-intro-to-rl-9b2c5336e0ec)
* [http://www0.cs.ucl.ac.uk/staff/d.silver/web/Teaching.html](http://www0.cs.ucl.ac.uk/staff/d.silver/web/Teaching.html)
* [Book Richard Sutton - the holy bible in Reinforcement Learning](https://drive.google.com/file/d/1opPSz5AZ_kVa1uWOdOiveNiBFiEOHjkG)
	

#### Identity-Theft in der Channel-Suite detektieren

*Ziel*: Gestohlene Identitäten/Logins in den Webportals automatisch detektieren und entsprechend alarmieren. Mögliche Ansätze sind z.B. Anomaly-Detection basierend auf dem Benutzerverhalten (z.B. Klicken / Tippen)

*Technologie*: Anomaly-Detection, User-Klassifizierung, Deep Neural Networks, Auto-Encoders

#### Fraud detection für Credit Transaction Data

*Ziel*: Das Erkennen von fraudulent Transactions mit Hilfe von Machine Learning liefert sehr hohe Genauigkeit im vergleich mit herkömmlichen, rule-based Systemen. Das Problem kann entweder als Supervised Learning (Klassizifierung mit massive imbalanced Klassen) oder als Unsupervised Problem (Anomaly Detection) angegangen werden.  

*Technologie*: Anomaly-Detection, Klassifizierung mit imbalanced Classes, Deep Neural Networks, Auto-Encoders, Clustering, t-SNE

*Links*:  
* [https://www.kaggle.com/janiobachmann/credit-fraud-dealing-with-imbalanced-datasets](https://www.kaggle.com/janiobachmann/credit-fraud-dealing-with-imbalanced-datasets)
* [https://www.kaggle.com/gpreda/credit-card-fraud-detection-predictive-models](https://www.kaggle.com/gpreda/credit-card-fraud-detection-predictive-models)
* [https://www.kaggle.com/maneesha96/credit-card-fraud-detection-using-autoencoders](https://www.kaggle.com/maneesha96/credit-card-fraud-detection-using-autoencoders)
* [https://www.kaggle.com/arjunjoshua/predicting-fraud-in-financial-payment-services](https://www.kaggle.com/arjunjoshua/predicting-fraud-in-financial-payment-services)
* [https://medium.com/swlh/anomaly-detection-using-rapidminer-and-python-9a83508460a5](https://medium.com/swlh/anomaly-detection-using-rapidminer-and-python-9a83508460a5) 

#### Exploratory Data Analysis (EDA) auf Credit Transaction Data

*Ziel*: Datenbestände, speziell Credit Transaction Data, enthalten of wertvolle Insights die mit Hilfe von Data Science aufgespürt werden können. Die Methoden und Tools werden unter dem Begriff Exploratory Data Analysis (EDA) zusammengefasst und beinhalten unter anderem Datenvisualisierung (Plotting), Dimensionality Reduction (z.B. PCA, t-SNE) und Unsupervised Machine Learning (z.B. Clustering).

*Technologie*: Plotting, Anomaly-Detection, Clustering, t-SNE, PCA

*Links*:  
[https://towardsdatascience.com/5-quick-and-easy-data-visualizations-in-python-with-code-a2284bae952f](https://towardsdatascience.com/5-quick-and-easy-data-visualizations-in-python-with-code-a2284bae952f)
* [https://ahmedbesbes.com/how-to-mine-newsfeed-data-and-extract-interactive-insights-in-python.html](https://ahmedbesbes.com/how-to-mine-newsfeed-data-and-extract-interactive-insights-in-python.html)
* [https://codeburst.io/overview-of-python-data-visualization-tools-e32e1f716d10](https://codeburst.io/overview-of-python-data-visualization-tools-e32e1f716d10)
* [https://www.kaggle.com/kabure/financial-hedging-eda-interactive-plots](https://www.kaggle.com/kabure/financial-hedging-eda-interactive-plots)
* [https://www.kaggle.com/gpreda/home-credit-default-risk-extensive-eda](https://www.kaggle.com/gpreda/home-credit-default-risk-extensive-eda)

#### Blockchain-Predictions - Lassen sich Cryptocurrency-Preise voraussagen?

*Ziel*: The good old Question: lassen sich Börsenkurse basierend auf historischen Daten vorhersagen? Konkret soll versucht werden, die Wahrscheinlichkeit von Preisveränderungen bestimmter Cryptocurrencies voraussagen

*Technologie*: Timeseries Prediction,  RNN, ARIMA

*Links*:
* [https://www.youtube.com/watch?v=7vunJlqLZok](https://www.youtube.com/watch?v=7vunJlqLZok)
* [https://www.youtube.com/watch?v=ftMq5ps503w](https://www.youtube.com/watch?v=ftMq5ps503w) 

#### Aus Design-Mockups Frontend-Code generieren?

*Ziel*: Wie gut funktioniert diese Technologie? Wie lässt sie sich evt. in naher Zukunft in den Entwicklungsprozess integrieren?

*Technologie*: Deeplearning, RNN, CNN

*Links*:
* [https://www.youtube.com/watch?v=pqKeXkhFA3I](https://www.youtube.com/watch?v=pqKeXkhFA3I) 
* [https://github.com/tonybeltramelli/pix2code](https://github.com/tonybeltramelli/pix2code) 
* [https://arxiv.org/pdf/1705.07962.pdf](https://arxiv.org/pdf/1705.07962.pdf) 

## A.I. / Machine-Learning Tutorials

#### Gute Machine Learning / Deep Learning Tutorials und Lehrgänge (zeitlich teilweise anspruchsvoll)
* https://www.coursera.org/learn/machine-learning
* https://www.pluralsight.com/courses/python-understanding-machine-learning
* https://developers.google.com/machine-learning/crash-course/
* https://eu.udacity.com/course/intro-to-machine-learning--ud120


#### Machine-Learning from Scratch: Ein Tutorial ohne Libraries und Tools

*Ziel*: Du interessierst dich für Machine-Learning und willst die Grundbausteine ohne komplexe Tools & Libraries wie z.B. Tensorflow verstehen?

In diesem Tool entwickelst du die simpleste Form des Machine-Learnings, Linear Regression, from Scratch (preferable in Python). Du lädst die Training/Test-Daten, definierst eine Loss-Function, implementierst eine simple Gradient Descent Optimization und trainierst dein Model. Mit einer einfachen Visualisierung wird wird der Learning-Prozess verständlich und du wendest dein trainiertes Model auf neue Daten an (Prediction).

*Technologie*: Machine-Learning, Optimization, Gradient Descend, Loss-Function

*Links*:
* [tutorials/machine-learning-from-scratch/P02_MachineLearningFromScratch.pdf](https://github.com/brunnurs/code-camp-2018/blob/master/tutorials/machine-learning-from-scratch/P02_MachineLearningFromScratch.pdf)

#### Deep Learning for Beginners

*Ziel*: Du weisst grundsätzlich was Machine-Learning ist und willst dich an Neural Networks und Deep Neural Networks versuchen? 

Dieses Tutorial erklärt Deep Learning Stück für Stück, angefangen bei einer simplen Logistic Regression über Hidden Layers bis hin zum Fully Connected Neural Network. Dabei werden alle wichtigen Themen (Sigmoid Function, Gradient Descend, Back Propagation) behandelt und verständlich erklärt.

Das Tutorial startet mit plain Python-Code, verwendet dann die berühmte sklearn-Library für Logistic Regression und implementiert schlussendlich fully connected Neural Networks mit Hilfe von Tensorflow und Keras.

*Technologie*: Logistic Regression, Neural Networks, Hidden Layers, Sklern, Tensorflow, Keras

*Links*: 	
* [https://www.kaggle.com/kanncaa1/deep-learning-tutorial-for-beginners](https://www.kaggle.com/kanncaa1/deep-learning-tutorial-for-beginners) 

#### Reinforcement Learning mit Atari Breakout

Du kennst dich mich Machine-Learning und Deep Learning bereits etwas aus und hast schon entfernt von Reinforcement Learning gehört? Im berühmten "Atari Breakout" lernst du, wie dein Agent mit Hilfe von Deep Reinforcement Learnig auch die besten “Breakout” Spieler schlagen kannst.

In diesem sehr angewandten Tutorial lernst du nicht nur die theoretischen Basics des Reinforcement Learning kennen, sondern auch wie diese mit Hilfe von Deep Learning auf echte Probleme angewandt werden können.

*Technologie*: Reinforcement Learning, Deep Learning, Convolutional Neural Networks

*Links*:
* [https://becominghuman.ai/lets-build-an-atari-ai-part-0-intro-to-rl-9b2c5336e0ec](https://becominghuman.ai/lets-build-an-atari-ai-part-0-intro-to-rl-9b2c5336e0ec) 

#### The statistical Approach: Machine Learning / Data Analysis mit R

*Ziel*: Du hast bereits von der Programmiersprache R gehört, die meist für statistical computing verwendet wird? Mit einigen einfachen Aufgaben lernst du die Sprache und IDE RStudio besser kenner und verstehst, welche Vorteile Data Analysis mit R bringt. Du analysierst Datasets visuell und implementierst, basierend auf deiner Analyse, geeignete Linear Regression Modelle.

Falls dir die Umgebung gefällt, kannst du dich an diversen Algorithmen (Logistic Regression, Decision Tree, Random Forests) und Analysetechniken (e.g. Timeseries-Analysis) versuchen.

*Technologie*: R, Rstudio, Linear Regression, Logistic Regression, Decision Tree, Random Forests, Timeseries-Analysis

*Links*:
* [A Statistical Approach to Machine Learning. Linear Regression starts in Chapter 4, Page 92)](https://github.com/brunnurs/code-camp-2018/blob/master/tutorials/statistical-approach/predictive_modeling_notes.pdf)

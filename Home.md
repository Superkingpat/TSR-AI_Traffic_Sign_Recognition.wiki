 Traffic Sign Recognition - TSR
 ![Contributors](https://img.shields.io/github/contributors/Superkingpat/TSR-AI_Traffic_Sign_Recognition) ![GitHub commit activity](https://img.shields.io/github/commit-activity/t/Superkingpat/TSR-AI_Traffic_Sign_Recognition) ![Last Commit](https://img.shields.io/github/last-commit/Superkingpat/TSR-AI_Traffic_Sign_Recognition) 

TSR je projekt za detekcijo, prepoznavo in beleženje prometnih znakov z mobilno napravo z pomočjo umetne inteligence na serverju. 

Naš namen je ustvariti varnejše okolje za vse udeležence cestnega prometa, bodisi vozniki, pešci ali kolesarji. TSR aplikacija omogoča telefonu spremljati promet in vas opozarjati na prehpde za pešce ali kolesarje, omejitve hitrosti, dela na cestišču itd.

Za prepoznavo in nadzor cestišca se uporablja dvodelna analiza slike z umetno inteligenco. Za lokalizacijo prometnih znakov na cestišču se uporablja [YOLOv8](https://github.com/ultralytics/ultralytics) od [Ultralytics](https://www.ultralytics.com), za treniranje katerega smo ročno anotirali več kot [1000 slik](https://app.roboflow.com/uni-qwrlr/driving-bfdzg/browse?queryText=&pageSize=50&startingIndex=0&browseQuery=true).

[![YOLOv8 logo](https://miro.medium.com/v2/resize:fit:1358/1*YQWYPi4uoT8RcG6BPbUoVw.png)](https://github.com/ultralytics/ultralytics)

Za klasifikacijo smo uporabljali Keras model DenseNet101, ki je dela [TensorFlow](https://www.tensorflow.org/tutorials/quickstart/beginner) knjižnice, za treniranje katerega smo uporabljali učno množico, ki je vsebovala okoli [90000 slik](https://univerzamb-my.sharepoint.com/:u:/g/personal/patrik_gobec_student_um_si/EYYisBJteiZJl5q1efYQeccBIVi3znCycz9KW-ghp77Njw?e=ll0q6K), dodatno smo te slike tudi augmentirali.

[![YOLOv8 logo](https://miro.medium.com/v2/resize:fit:2560/0*BrC7o-KTt54z948C.jpg)](https://keras.io)

# User summarization

Ho trovato un po' di informazioni sul dataset SumMe [su questo link](https://github.com/robi56/video-summarization-resources). 
Quello che ci interessa è questo: 

> The Video Summarization (SumMe) dataset consists of 25 videos, each annotated with at least 15 human summaries (390 in total). The data consists of videos, annotations and evaluation code, as used in this paper. The groundtruth is a new paradigm in evaluation as it stems from a psychological experiment and allows a consistent automatic evaluation, rather than a user study each time there is a new summary result. Download You can download the data (Size: 2.2 GB) from: http://www.vision.ee.ethz.ch/~gyglim/vsum/ References Creating Summaries from User Videos Michael Gygli, Helmut Grabner, Hayko Riemenschneider and Luc Van Gool published in ECCV 2014, Zurich.

Nello specifico ci interessa questa frase:

> each annotated with at least 15 human summaries 

Analizziamo il dataset `eccv16_dataset_summe_google_pool5.h5` che si trova nella cartella `datasets`. 

```python
    dataset_path = 'datasets/eccv16_dataset_summe_google_pool5.h5'
    dataset = h5py.File(dataset_path, 'r')
    video1 = dataset['video_1']
    print(video1.keys())
```

Otterremo le seguenti chiavi:

```
    # [
    #   'change_points', 
    #   'features', 
    #   'gtscore', 
    #   'gtsummary', 
    #   'n_frame_per_seg', 
    #   'n_frames', 
    #   'n_steps', 
    #   'picks', 
    #   'user_summary', 
    #   'video_name'
    # ]
```

Andiamo a vedere quanti frame ha il video 1: 

```python
    print(video1['n_frames'][...])
```

Il video ha 4494 frame. Se ispezioniamo la chiave `user_summary` di `video1` otterremo come valore una matrice binaria 15x4494. 
Quello che suppongo è che ognuna delle 15 righe corrisponde ad una valutazione manuale dell'utente, frame per frame (questo spiega il numero di colonne pari al numero di frame), dove il valore è 1 se accade qualcosa, o è 0 altrimenti. 

In tal caso dovremmo generare questa matrice artificialmente, con i csv generati dal simulatore. Ho già pensato a come fare, ed ho inserito uno script su 'utils/generate_user_sum.py' che fa proprio questo. Lo script si utilizza nel seguente modo: 

```
python generate_user_sum.py <path_del_csv.csv> <numero_di_frame> 
```

Per generare una matrice binaria completa, necessitiamo del numero di frame totali del video, dato che il file csv ci segna il frame solo quando appare un oggetto. 









## Dataset description

| Key             | Description |
| :-------------- | :---------- |
| change_points   |             |
| features        |             |
| gtscore         |             |
| gtsummary       |             |
| n_frame_per_seg |             |
| n_frames        |             |
| n_steps         |             |
| picks           |             |
| user_summary    |             |
| video_name      |             |

## Code 

```python
import h5py

file = h5py.File('datasets/eccv16_dataset_summe_google_pool5.h5', 'r')

video = file['video_1']

for key in video.keys():
    print('+' * 50)
    print(key)
    print(video[key].shape)
    print('+' * 50)
```

## Descrizione feature

Dato un video `V` con `n` frame si selezioneranno solo `n // 15` frame, nello specifico solo i frame con indice multiplo di 15. 
I frame selezionati vengono dati in pasto alla ResNet-101 modificata, che da in output un vettore di dimensione 1024. 
Per ognuna di queste feature si calcola un gt-score, che in SumMe corrisponde a `(utenti che hanno segnato il frame)/(utenti totali)`, ma avendo un solo user summary che corrisponde alla esatta trascrizione degli oggetti nel video, avremo che il gtscore sarà 1 se nel frame selezionato c'è un oggetto, 0 altrimenti.




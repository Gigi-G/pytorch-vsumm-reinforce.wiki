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

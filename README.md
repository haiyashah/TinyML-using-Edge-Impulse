q1-1 Link to dataset 

[https://drive.google.com/drive/folders/1ojLJ8PiMCB1KxNw3dXCHX0pop9Mx3gHv?usp=sharing](https://drive.google.com/drive/folders/15vTrx-WDYQ_OJ6y8tV5x7Aksg3iM5iXm?usp=drive_link)

Dataset was too large to be uploaded as a github folder, hence am attaching the link to the folder

----

q1-5 Link to video

https://drive.google.com/file/d/1G0CD8dUnvFLUNm-eYLr411u9IOb_OCzu/view?usp=sharing

----

q2

Based on the EON Tuner results, yes, I am using a good and basically optimal model for the Raspberry Pi 4. I set the target inference time to 200 ms, and the tuner found models that run in only about 1 ms, which is way faster than needed.

The best two models were mfe-conv1d-30b and mfcc-conv2d-f26. Both got 91% accuracy and used very little RAM and ROM. This shows that the small Conv1D and Conv2D models work well on the Raspberry Pi.

Some other models like the mfe-conv2d with augmentation got only 11% accuracy, and mfe-mobilenetv2-18d did not perform well within the time limit. So the simpler models were actually better.

So the tuner results show that my current architecture is already close to optimal for Raspberry Pi 4 because it is fast, small, and still gives high accuracy.



[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/PspAtuvz)

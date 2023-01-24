Figures below show the performance comparison of reservoir computing and commonly-used alternative methods in audio prediction. To compare the methods,two different audio examples were taken from [1](the links for the audio is provided below) both with a duration of five seconds and a sampling rate of 44100 Hz. The first one is a short recording of a Jazz quartet and the second an orchestra composition by Beethoven. 27 dropout were generated at random locations within each audiofile, resulting in two percent of corrupted audio. A short extract with dropouts from the first audio example is shown in Figure 3. The prediction performance of reservoir computing for both examples is compared to two commonly used alternative models: a pattern matching algorithm (PatMat) and a linear autoregressive (AR) model.

![image](https://user-images.githubusercontent.com/87525173/214425728-51dcdc43-6c2e-49c5-ac1a-844d94d5824b.png)


![image](https://user-images.githubusercontent.com/87525173/214415571-245f528c-9395-4b4d-b705-8fbdaeab8b2b.png)


The links for the audios:


[Original Beethoven](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/0.Original-b.wav)

[Original Jazz](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/0.Original-j.wav)


[Dropouts Beethoven](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/1.Dropouts-b.wav)

[Dropouts Jazz](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/2.ReservoirComputing-j.wav)

[Reservoir Computing Beethoven](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/2.ReservoirComputing-b.wav)

[Reservoir Computing Jazz](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/2.ReservoirComputing-j.wav)

[AR Beethoven](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/4.AR-b.wav)

[AR Jazz](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/4.AR-j.wav)

[PatMat Beethoven](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/5.PatMat-b.wav)

[PatMat Jazz](https://github.com/sekinyilmaz/Reservoir-Computing-Group-8/blob/99d888ae2101f2ec19b4fb6fccd483870c051f2b/5.PatMat-j.wav)

**To conclude reservoir computing is the optimal method for audio prediction.**

References:
[1]
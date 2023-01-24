1) what is reservoir computing?

2) why is it a powerful tool?
The function of the reservoir can be compared to that of the kernel in support vector machines be compared to that of the kernel in support vector machines [7], with the crucial difference that reservoirs are inherently temporal and therefore well suited for audio signals: inputs drive the non linear reservoir and produce a high-dimensional dynamical ”echo response”, which is used as a non-orthogonal basis to reconstruct the desired output signals by a linear combination. This strategy
has the advantage that the recurrent network is fixed and simple offline or online algorithms for linear regression can compute the
output weights, therefore training cannot get stuck in a local minima. It has been demonstrated on a number of benchmark tasks,
that reservoir computing methods are often able to vastly outperform other state-of-the-art algorithms for nonlinear dynamical system modeling.

3) application areas?

nonlinear system identification of a tube amplifier emulator algorithm, nonlinear audio prediction, as necessary in a wireless transmission of audio where dropouts may occur, and automatic melody transcription out of a polyphonic audio stream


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
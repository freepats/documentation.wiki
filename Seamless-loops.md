After recording a series of samples from a musical instrument, the next step is processing the sounds. And among all tasks, loops are frequently the most time consuming part of sample editing.

This document tries to answer a few tipical questions of loop creation. Since it's a huge topic, we won't be able to cover everything, though it will be expanded as time allows.


## When are loops needed

Some instruments produce sounds with limited duration. It's the case of the piano, acoustic guitar, drums, xylophone, and most percussive instruments. Those instruments can be recorded at full length, ultil they become inaudible due to the natural decay of their notes, and loops won't be needed.

Sometimes an instrument may have a long decay, such as piano bass notes. Loops can be created to make a smaller version of the full sound bank; they are not needed but sometimes can be useful.

There are instruments which their sound don't decay among time, such as a pipe organ, and it's also the case of most wind and bowed string instruments. Even if some of them can't actually produce an infinite sound without introducing small pauses (the musician has to breathe), it's commonly expected that their digital recreation could seamless sustain forever. Loops are needed for them.


## Loop creation

Let's look at the visual representation of a sample, as it's commonly displayed by audio editing programs.

![](Images/attack-sustain-release.png)

The attack part may have a percussive or accented sound, and is usually fast ascending in amplitude. Depending on the instrument, it may be folowed by a decay (descending amplitude). When the sound becomes stable, the sustain part starts. The release part happens at the note off, and it's much influenced by room's reverberation.

Loops are created within the sustain part, the middle and most stable part of the sample.


## Methods for creation

There are a lot of different methods. One method may give good results for a particular sound and very bad for others. Even with the same instrument, one method may be good for bass notes and other may be better for treble. Some methods require experience in sound editing, and high levels of patience and perseverance.

We could search for natural loop points, either manually or with the help of [specialized programs](http://loopauditioneer.sourceforge.net/). This method tends to work better on some synthesized sounds, but it is unlikely to return good results with most acoustic instruments, where the sound is continuosly changing.

It's not possible to detail everything here, because we would need to write a whole book. We are just going to provide a few examples for one of the most popular methods: crossfading samples. It can work in many scenarios, and it's one of the easiest methods. On the other side, sometimes it can mangle the quality of the samples and requires a lot of trial and error, which can become tedious.


## Crossfading a sample with itself

Crossfading is a popular method commonly used with music loops, which are used to create compositions by using repeated patterns. While the concept is similar, creating a loop for one sample is different to creating a music loop, and it may not always work.

By using this method, we are creating loops "by force". This means that part of the loop has to be modified, to ensure that the ending matches the starting point and provides a smooth transition.

There are a few inconvenients: crossfading an individual sample with itself may produce audio **phase cancellation** and other problems that could affect the quality. We should try to avoid those artifacts whenever possible, though a certain degradation is unavoidable, specially on sounds with rich harmonic content.

Note that the term "sample" can be confusing, because it may refer to two different things: in the context of sound banks, we usually use the term "sample" to mean an individual note recorded from a musical instruments. In the context of audio editors, the term "sample" refers to each individual digitized value of the waveform, usually represented as a dot or vertical line when zooming in. To avoid confusion, I'll use the term "waveform" to refer to the whole audio sample (one note of the instrument) along next sections.

### Begin by cutting the start of the waveform

![](Images/trim-sample-start.png)

It's not strictly required to cut the waveform first, but if you plan to do it, it's better to do it now. If done at a later time, remember to substract the number of removed samples from loop values.

### Duplicate and displace the waveform

Create a copy of the waveform into a new audio track. These examples are made with [Audacity](https://www.audacityteam.org/), you can use any other multi-track audio editor that you are comfortable with.

Displace the second audio track to the right until the desired end of loop in the first track is close to the start of loop in the second. Check the following image for reference.

![](Images/crossfading1.png)

Take note of the start and end loop points, we'll need them later. They should be expressed in samples, not seconds, because we need them to point out exact positions within the waveform.

![](Images/selection-samples.png)

TO DO: This section needs to be continued

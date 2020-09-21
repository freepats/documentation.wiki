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

There are a lot of different methods. One method may give good results for a particular sound and very bad for others. Even within the same instrument, one method may be good for bass notes and other may be better for treble. Some methods require experience in sound editing, and high levels of patience and perseverance.

We could search for natural loop points, either manually or with the help of [specialized programs](http://loopauditioneer.sourceforge.net/). This method tends to work better on some synthesized sounds, but it is unlikely to return good results with most acoustic instruments, where the sound is continuosly changing.

It's not possible to detail every different method here, because we would need to write a whole book. We are just going to provide a few examples for one of the most popular methods: crossfading samples. It's a method that can work in many scenarios, and it's one of the easiest methods. On the other side, sometimes it can mangle the quality of the samples and requires a lot of trial and error, which can become tedious.


## Crossfading a sample with itself

Crossfading is a popular method commonly used with music loops, which are used to create compositions by using repeated patterns. While the concept is similar, creating a loop for one sample is different to creating a music loop, and it may not always work for our case.

By using this method, we are creating loops "by force". This means that part of the loop has to be modified, to ensure that the ending matches the starting point and provides a smooth transition.

There are a few inconvenients: crossfading an individual sample with itself may produce audio **phase cancellation** and other problems that could affect the quality. We should try to avoid those artifacts whenever possible, though a certain degradation is unavoidable, specially on sounds with rich harmonic content.

TO DO: This sections needs to be continued

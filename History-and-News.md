## 2025.08.22

Here are some updates to keep you informed about FreePats' current activities.

Chickering & Sons Piano Samples.

![](Images/ChickeringPiano.jpg)

We're working on a set of samples provided by Jeff Stauffer from a Chickering & Sons piano, which is the biggest challenge we've faced to date with its 12 velocity layers, each with 88 notes and note-off sounds.

Adapting FreePats to Modern Music Production.

Meanwhile, the world of digital music production has evolved astonishingly in recent times, and we've been thinking about how to adapt FreePats to match these new developments. This is a huge challenge that's causing us some headaches.

We're looking into HISE, a tool that could help us build plugins with more user-friendly interfaces trying to get closer to what a professional musician expects today. But that's only one part of the equation.

A major leap has recently occurred with generative AI, spectral modeling synthesis and other algorithms that allow for amazing things. It's now possible to record violinists playing their violin, simply by having them perform pieces of music or improvisations, without the need to record the samples separately, without having to cut and classify the samples into layers and dynamics, and without processing everything into a sound bank. Software can learn how the instruments sounds directly from live performances. If we then pass a MIDI sequence to the trained model, it can render the MIDI sequence into a more authentic and natural violin audio track than we could ever achieve with samples. All of this with a tiny fraction of time and effort.

These new technologies aren't popular with everyone; there are conflicting opinions among our collaborators. But the truth is, this is already being used in the professional field, and we can't ignore it or we'll be left disconnected from the world.

So, how can we update FreePats to be considered a viable alternative in the current professional sound production environment? Are there any tools in the world of free software that are being updated to match modern developments and that we can use as a base?

We don't have answers to these questions yet, we're still trying to figure it out.

## 2024.03.30

![](Images/ButtonAccordionHN.jpg)

We have a [new sound bank in our archive](https://freepats.zenvoid.org/Organ/accordion.html#ButtonAccordionHN) from a button accordion. It has been made possible thanks to the work of several people: Jeff Stauffer recorded the instrument in November 2023, and sent the recording to the FreePats project thanks to the intermediation of Piotr Barz. The processing of the samples and creation of the sound bank has been made thanks to the work of [michael02022](https://github.com/michael02022).

## 2022.09.12

Our new electric guitar sound banks ([clean](https://freepats.zenvoid.org/ElectricGuitar/clean-electric-guitar.html) and [distorted](https://freepats.zenvoid.org/ElectricGuitar/distorted-electric-guitar.html)) are now published. To avoid delaying the release forever, some features were postponed and will be added progressively in future versions:

* More samples.
* Muted variant.
* Neck pickups variant.
* Small version, to be used inside the General MIDI sound bank.
* Note-off sounds. They can greatly boost the realism.

They are an improvement over the older electric guitar sound banks, and they should continue to improve as new versions are made. We will focus on other instruments for now, but we plan to return to guitars soon.

## 2022.07.11

Samples under GPL+exception and CC-BY licenses are now deprecated, by users' feedback. Previously, GPL content had to be accompanied by a special exception in order to be accepted into FreePats. The exception avoids the GPL to be transfered to your own compositions, which fixes the main concern, but it continues to be a complex license for sound samples and makes many users uncomfortable.

The GPL+exception was first used by FreePats more than 15 years ago, and Creative Commons CC0 didn't exist by then. Most instruments in our archive are already converted to CC0, and the remaining are going to be relicensed (with due permission from all authors) or recorded again. We are recording new electric guitars that will replace our current GPL ones (somewhat slow, but progressing).

CC-BY license is a different case. It's sometimes disliked because its attribution requirement. I personally don't consider that providing credits is a bad thing, quite the opposite, I think it's morally correct to do so. But sometimes it may be inconvenient, depending on how music is distributed. It's currently not clear if CC-BY content will be deleted from our archive or just make CC0 alternatives and continue to include both.

And finally, we have another issue in the works, about works in the *public domain* without CC0. As you may know, Creative Commons CC0 is essentially a public domain dedication, but it also contains a permissive license as fallback for countries where dedicating a work into the public domain is not possible. We think that the fallback is very important. The core of FreePats developers are in one of those european countries where the concept of *public domain* is widely different than the one in USA.

[The GNU project says](https://www.gnu.org/licenses/license-list.en.html): *If you want to release your work to the public domain, we encourage you to use formal tools to do so. We ask people who make small contributions to GNU to sign a disclaimer form; that's one solution. If you're working on a project that doesn't have formal contribution policies like that, CC0 is a good tool that anyone can use. It formally dedicates your work to the public domain, and provides a fallback license for cases where that is not legally possible.*

FreePats doesn't currently have formal contribution policies, and I think that it would be much easier to simply direct authors to CC0 in first place. But sometimes we may not be able to reach all authors, or they may refuse to use CC0... in those cases and to be safe, public domain samples won't be accepted.

## 2021.08.14

![](Images/EGuitarFSBS.jpg)

I'd like to announce that an effort to improve the entire guitar section of FreePats is in progress, updating the older samples and finally completing the missing entries. There is a [preview of the new electric guitar already available for download](https://freepats.zenvoid.org/Testing/electric-guitar.html). The final version is going to have each individual semitone sampled multiple times, neck, bridge and middle pickups, finger and pick variations, and maybe note-off samples. Since it's becoming a large sound library, smaller versions are planned as well.

Acoustic guitar and basses could be delayed a bit as I'd prefer to upgrade our recording equipment (which is still extremely basic) before starting the sampling sessions.

Your suggestions are appreciated, and if you are an user of [Guitarix](https://guitarix.org/), please send comments about your preferred presets, they may be used for the upcoming distorted guitar sound banks.

## 2021.03.04

![](Images/Bagpipes.jpg)

[Here it is the first version of the bagpipe sound library](http://freepats.zenvoid.org/Ethnic/bagpipe.html) for your music compositions. I'd like to thank to Gilles Sadowski for sampling the instrument so carefully, with many iterations, reporting issues, and helping with the finetuning. Bagpipes have a few particularities that made very challenging to capture its sound inside a digital sound bank, it was a long but very interesting process.

It's going to be integrated into the General MIDI sound bank, and a larger version with randomized samples and higher quality is in the works.

## 2020.11.15

I've been working with Gilles Sadowski, the owner of the instrument and creator of the samples, to make a sound bank of a bagpipe. We would like to publish a preview version soon.

Editing and preparing samples is a time consuming process, and there is one task in particular that is responsible of many sound banks stalled in our waiting queue: creating good seamless loops. They are required for the bagpipe, and in general for any instrument that have no decay (natural decreasing of volume until the note becomes silent, like a piano).

We were wondering if there is something that could be done to speed up things.

More hands working would be nice. There is a (currently incomplete) [document with basic instructions for creating loops](https://github.com/freepats/documentation/wiki/Seamless-loops), on a page of the FreePats' wiki. Those instructions are intended for people who want to help with editing but don't know where to start.

A faster method of creating seamless loops would be even better. We are researching several programs and algorithms, though it's not as easy as it may seem on first sight. Until something better is found, manual methods continue to be the only option to make good loops.

A third option would be to publish some sound banks without loops, and update them when possible.

Or maybe we should automatically make simple crossfaded loops, they won't be as smooth as the carefuly programmed ones, but probably better than no loop at all.

Feel free to comment and suggest your ideas.

## 2020.11.02

A [timpani sound bank](https://freepats.zenvoid.org/Percussion/orchestral-percussion.html) is now available into the orchestral percussion section, made from CC0 samples by Versillian Studios. It will be used soon to fulfill the General MIDI instrument #48. Contains multiple round-robin samples, one velocity layer (more are planned on a later update), and responds to the note range C2 to D4.

The sound bank took more time than expected due to tuning. Timpani are used on orchestral music as a chromatic percussion instrument, using a set of different sizes and by modifying the pitch of each drum individually (usually via a pedal mechanism). The pitch of the original samples wasn't known, and attempts to automatically identify them by software didn't work in this case. They had to be manually tuned one by one and it may still have mistakes, please send your improvements if you find out of tune notes.

## 2020.10.01

We recently updated the style sheets of FreePats' web site to better support mobile and touch screen devices.

![](Images/FreePatsWebMobile.png)

A significant part of users browse the web with mobile devices, as our stats shows. Times have changed, and our old template was not easy to use on those devices with constrained horizontal space.

While it continues to be the same simple web site as before, it now reflows its elements when needed. This new template uses modern features of style sheets, please report bugs if you find something broken.

## 2020.07.18

We have published more instruments into FreePats' archive: [tenor saxophone](http://freepats.zenvoid.org/Reed/saxophone.html), [concert harp](http://freepats.zenvoid.org/OrchestralStrings/harp.html) and [xylophone](http://freepats.zenvoid.org/ChromaticPercussion/xylophone.html). They are made from samples of the Versillian Community Sample Library (VCSL), a CC0 sample collection created by Versilian Studios LLC. Unlike other sample libraries that claim to be free, these are truly original and published under permissive terms, without hidden gotchas, so we can safely use them. There is still room for improvement into the recently published sound banks, but they are already very usable. Updates and enhancements will follow, and we'll continue to include VCSL content into FreePats.

Besides that, Sam Gossner, founder of Versilian Studios, has been very kind repying to my emails and confirmed that an update is in the works which will include many woodwind instruments. This is good news, as we can focus on improving guitar and ethnic sections in parallel, avoiding duplication of efforts. Hopefully, our General MIDI coverage will boost in the following months.

## 2020.05.25

During last weeks, a few new electronic and synthesizer sound banks have been added to FreePats' archive. Due to the current situation, it continues to be difficult to travel and meet musicians, so it seems an opportunity to improve our electronic content until we can fully resume the acoustic instrument recordings.

There is a new [Synthesizer Drum Kit](http://freepats.zenvoid.org/Percussion/electric-percussion.html#FSynthPercussion), and the following sound banks in the Synthesizer Lead, Pad and Effects categories:

* [Synth Fifths](http://freepats.zenvoid.org/Synthesizer/synth-lead.html#Fifths) (General MIDI #87)
* [Synth Bass & Lead](http://freepats.zenvoid.org/Synthesizer/synth-lead.html#BassLead) (General MIDI #88)
* [Synth Pad Choir](http://freepats.zenvoid.org/Synthesizer/synth-pad.html#Choir) (General MIDI #92)
* [Synth Soundtrack](http://freepats.zenvoid.org/Synthesizer/synth-effects.html#Soundtrack) (General MIDI #98)
* [Synth Sci-Fi](http://freepats.zenvoid.org/Synthesizer/synth-effects.html#SciFi) (General MIDI #104)

A few older sound banks have been revamped too. FreePats' synthesized sounds may remind of famous vintage synthesizers, but it's important for us to always remain original, without directly copying from commercial products. Everything has been programmed with free software synthesizers, like ZynAddSubFX, Yoshimi, Geonkick and Surge. A big part of this work was contributed to FreePats by 快乐爱的小精灵 (Elf of Happy and Love), who kindly supplied a bunch of sounds produced with free software synthesizers.

## 2020.04.01

The global virus outbreak slightly altered our plans, as in most of the world, unfortunately. Medialab-Prado, the place where some of us meet, is temporary closed, but nevertheless there are good news to announce: thanks to Piotr Barcz, who sampled his Francis Bacon piano, we can now enjoy a piano sound with an authentic honky-tonk tone. He sent the samples to us and we were working to create the sound bank, which is now [ready to download](http://freepats.zenvoid.org/Piano/honky-tonk-piano.html#PianoFB).

The "honky-tonk" piano is the instrument #4 of the General MIDI standard. Previously, we had plans to simulate its particular sound by applying chorus filters to a normal piano, because it's not easy to find a piano like this nowadays, but thanks to Piotr we now have an authentic one.

![](Images/PianoFB.jpg)

## 2020.02.12

We now have a [ocarina](http://freepats.zenvoid.org/Wind/ocarina.html#Ocarina1) sound bank, and it became the ocarina (program #80) in FreePats' General MIDI sound set. It was recorded from a real ocarina thanks to Xavimart, and after that it took a lot of time to process the raw recordings, but it was worth it.

## 2019.12.28

[Glass](http://freepats.zenvoid.org/ChromaticPercussion/glass.html) instrument is ready. It's made from glasses of water tuned into chromatic sounds. It was recorded on October 2019, initially as an example for a workshop in Medialab-Prado. It turned out more interesting than expected and it's now transformed into a sound bank.

![](Images/Glasses-of-water.jpg)

## 2019.05.31

A [kalimba](http://freepats.zenvoid.org/Ethnic/kalimba.html) has been added to our sound bank collection. It was recorded months ago, but we finally managed to produce a sound bank for it.

![](Images/Kalimba1.png)

## 2019.04.30

A new version of the [hang tuned in D minor](http://freepats.zenvoid.org/ChromaticPercussion/hang.html) is available. The most noticeable change is the addition of D5 notes in the drum kit for Hydrogen, which were omitted in previous versions.

## 2019.04.22

The [world percussion drum kit](http://freepats.zenvoid.org/Percussion/world-and-rare-percussion.html) is published. This is the first version, which only includes a few sounds, but we prefer to publish it by small steps to avoid delaying it forever. It should be eventually expanded with many more.

## 2019.04.08

On January 2019 we had a sampling session with Xavimart (Javier), a musician that maintains a collection of musical instruments from many places around the world. He granted us access to his collection and helped with the performance and recording for all day long.

![](Images/World-instruments-20190103.jpg)

We were recording a few percussion and wind sounds, mainly for an African themed videogame that we are working on. Some of them will be included on a percussion sound kit for Hydrogen Drum Machine that we are assembling for FreePats. A kalimba was recorded again. We recorded a kalimba before, which we used, but it was never turned into a sound bank. It could be released when we finish to assemble its sound bank, in the not too distant future (hopefully).

## 2018.11.10

FreePats is launching [a Patreon campaign](https://www.patreon.com/freepats) today. During years, everything has been financed by our own resources and contributor's free time. Things evolved steady, but very slow. It's the first time that we try to give a boost to FreePats with user supported donations, and we are excited to try new ways to advance. If there is any income, it will be invested in the project itsef, making it advance faster. If we could rent professional studios, hire expert musicians and technicians, the quality of our provided content will also improve. If the campaign is not successful and there is no income, I will personally continue paying for the costs of servers and we will continue to work like before. Slow as ever, but FreePats will continue in either case, you can rest assured.

## 2018.05.20

The is now a [wooden recorder](http://freepats.zenvoid.org/Wind/flute-family.html#Recorder1) in the FreePats archive, it will become instrument #75 (Recorder) in our General MIDI sound bank. Samples were performed and sent by Eugene Vlaskin. A small sound bank is published, and a bigger one with more samples should be available later.

## 2018.03.14

A sample pack of a [jaw harp](https://en.wikipedia.org/wiki/Jew%27s_harp) is uploaded to the FreePats archive, by courtesy of Eugene Vlaskin, who recorded and sent it to the FreePats project.

## 2017.08.16

Tyler Dence sent a few emails through the [FreePats mailing list](http://lists.zenvoid.org/listinfo.cgi/freepats-zenvoid.org), about recording a clarinet and creating a sound bank. A few days later the clarinet is uploaded and it has become instrument #72 in the new FreePats GM sound bank.

## 2017.07.11

A [hang](https://en.wikipedia.org/wiki/Hang_(instrument)) was recorded at the [Medialab-Prado](https://www.medialab-prado.es/en/medialab) auditorium in Madrid (Spain). The hang is not in the General MIDI sound set, but it constitutes a nice standalone addition to the collection.

## 2017.02.17

On February 14th of 2017 there was an event in the auditorium of [Medialab-Prado](https://www.medialab-prado.es/en/medialab) center in Madrid (Spain), celebrating the "I love Free Software" day proposed by the [FSFE](https://fsfe.org/). Among many talks and free software communities, FreePats was invited to present its project and show a demonstration of free sound banks to the public.

At the end of the presentation, we told the audience that they could help us to record the General MIDI instrument number 127 (Applause), which will be subsequently published under a free license and included
in the new FreePats GM sound bank. The wonderful people at the auditorium gifted us with an impressive applause that has become our GM instrument #127.

There were musicians among the attendants that offered their support to record their instruments, so we can expect more free soundbanks during this year.

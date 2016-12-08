In the same spirit as [free software](http://www.fsf.org/about/what-is-free-software), sound samples in the FreePats project are distributed under free licenses. Any uploaded content must be original, its origin and authors must be known and it must be published under a [suitable license](http://freepats.zenvoid.org/licenses.html).

Feel free to contribute or get involved via the [mailing list](http://lists.zenvoid.org/listinfo.cgi/freepats-zenvoid.org). If you want to start a new task, please send an announcement in the mailing list to avoid duplication of efforts.

## Record a new instrument

If you have access to a real musical instrument, it can be recorded to create a sound bank. See the [[list of instruments|List of missing instruments]] and find which ones are missing.

* Record sound samples at 44kHz 16bit or more.
* Use good quality microphones and an acoustically adequate room if possible.
* Document all information that you have about the original instrument, microphones, recording equipment and conditions. Include photos if you want.

Please visit this page for more information about sampling: [[How to record an instrument]]

## Create a new sound bank

You can create a sound bank, either using sound samples recorded by yourself or taking sound samples from an instrument in the FreePats archive that has not been converted to a sound bank format yet.

There are several [[free software programs|Free software programs]] that can be used for this task.

[To do: we need tutorials for editing raw samples and creating different formats of sound banks]

## Create a small version of a sound bank

A smaller, lower quality version of a sound bank is sometimes useful, when full quality is not required and to use less resources. That's specially important within mobile applications.

If a high quality version of the same sound bank already exists, it should be easier to create a small version:

* Remove velocity and randomization layers. They add a lot of size, and depending on the intended usage they may not be required.
* Reduce the number of samples per octave.

Sometimes velocity layers may be simulated by creating filtered layers, which take almost no additional space. The correct number of samples per octave to avoid noticeable artifacts will vary depending on the instrument, if you can notice a transition between different samples then you'll probably need to put another one in the middle.

## Documentation

We are moving the old documentation to this pages, and hopefully expanding it. Please contribute tutorials and examples about installing and using sound banks within free software programs, creating and editing new sound banks, audio processing, synthesizers, technical details about sound bank formats...

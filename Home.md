Pix2 is not a [Gallery](http://gallery.menalto.com/) clone! Gallery is awesome, but it includes editing and administration features. I do not want those - they add security concerns and complexity that I'd rather not deal with.

I have been using the [Yappa](http://sourceforge.net/projects/yappa/) php-based photo album for years. It certainly gets the job done, but it (IMHO) is not particularly well-written and has some flaws that I would like to correct. I modified it over the years to support video playback and made other changes, but the original author hasn't updated it since 2002, I no longer mess with PHP as much as I used to, and well... I'm moving on.

Since my current language of choice is Python, I decided to seek out a photo album that is written in that language. [Pix](http://pix.sourceforge.net/) seemed to fit that bill, but it seems to be a dead project. There is another dead project, [QuickyPix](http://freecode.com/projects/quickypix), that builds on Pix. IMHO, QuickyPix is written better, but adds too much complexity in the form of administration and editing features.

So I set out to resurrect Pix. So far I have improved the base Pix code a little to get it working out-of-the-box on my own Mac and on my own FreeBSD server, and with Apache's CGI support as well as the really-simple-to-debug-with "python -m CGIHTTPServer". I gave it a single configuration file instead of making you go into each class to search for global variables. I replaced delicate path juggling code with Python built-in os.path goodness. I fixed some potential security issues using system calls by switching to to the subprocess module. Now I will slowly bring over some of the better aspects of QuickyPix.

I have tagged the last version of Pix (v1.3.1) as well as my altered version of it (v1.4.0). I will keep a bug-fix version of the 1.4.x series going indefinitely. My current plan to bring over QuickyPix changes will result in a new 2.x series of tags.

[View Roadmap](https://github.com/GitRay/pix2/wiki/Roadmap)

Seriously, "python -m CGIHTTPServer" is just awesome. "cd" into your pix2 directory and type that and _boom_, instant CGI server on port 8000.
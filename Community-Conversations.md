September 16, 2015: IRC Conversation discussing where to begin developing plug-ins in GIMP.

```xml
22:23 < samrocketman> Hey all, so having a bit of trouble figuring out where to start with developing a new GIMP plugin.
22:23 < samrocketman> I've gotten GIMP to successfully build.
22:24 < samrocketman> And I see the plug-ins directory in the GIMP source.
22:24 < samrocketman> However, there's very few comments and it's not obvious where there's a good place to start.
22:24 < samrocketman> Any hints or tips would be great.
22:24 <@schumaml> what is the plug-in supposed to do?
22:25 < samrocketman> It's going to create bindings for creating plugins in JavaScript.
22:26 < Mikachu> you probably want some more consensus on how that should be designed first
22:34 < mitch_> samrocketman: are the javascript things going to be executables, like python scripts, or just interpreted scripts like 
                script-fu?
22:34 < samrocketman> mitch_: which would be preferred?
22:34 < samrocketman> I was thinking like script-fu.
22:34 < samrocketman> But I know that with node.js they can be executables.
22:35 < mitch_> samrocketman: i have no clue about node.js :)
22:35 -!- sfreeman2494 [vagrant@hnt.1909.wlanwireless-pennnet.upenn.edu] has joined #gimp
22:35 < samrocketman> Mikachu: Still thinking about that.
22:35 < samrocketman> Mikachu: Currenlty looking for a place to start even with planning.  As I've not written a plugin before.  I'm trying to 
                      lead some students with developing a plugin for GIMP.
22:35 -!- pragupta [vagrant@hnt.0570.wlan.wharton.upenn.edu] has joined #gimp
22:35 < mitch_> samrocketman: if you want scripts like script-fu, start with looking at script-fu :)
22:35 < samrocketman> At least the start of it.
22:35 < samrocketman> Hmmm, I'll look at it now.
22:36 < samrocketman> I found plug-ins/script-fu
22:36 < mitch_> samrocketman: otherwise you need stuff like the #!/foo/bar/binary and make sure that thing inits correctly to interpret the 
                script in the gimp context
22:36 < sfreeman2494> Hi I will be working with pragupta on a student project mentored by samrocketman.
22:37 < mitch_> samrocketman: that's it
22:37 < mitch_> samrocketman: look for the file that has run() and query() and study those
22:38 -!- akk [akkana@71-222-246-98.albq.qwest.net] has joined #gimp
22:38 -!- timj [timj@p4FC96B86.dip0.t-ipconnect.de] has quit [Quit: Leaving.]
22:38 -!- timj1 [timj@p4FC96B86.dip0.t-ipconnect.de] has joined #gimp
22:38 < mitch_> where does dtschump hang out on irc?
22:41 <@Wilber> Michael Natterer master * bbe667f gimp : libgimp: deprecate GimpAspectPreview's GimpDrawable API
22:41 <@Wilber> Michael Natterer master * 7f2d5eb gimp : plug-ins: use the new drawable_ID-based GimpAspectPreview API
22:42 < samrocketman> Thanks mitch_ I'm grepping the source for those now.
22:42 -!- pragupta [vagrant@hnt.0570.wlan.wharton.upenn.edu] has quit [Ping timeout: 185 seconds]
22:44 -!- Irssi: Pasting 32 lines to #gimp. Press Ctrl-K if you wish to do this or Ctrl-C to cancel.
22:46 -!- sfreeman2494 [vagrant@hnt.1909.wlanwireless-pennnet.upenn.edu] has quit [Ping timeout: 184 seconds]
22:46 < samrocketman> mitch_: I found script_fu_run in script-fu.c.  There's also *_run functions in other libs.  Is that the run() you were 
                      referring?
22:47 -!- pragupta [vagrant@hnt.0570.wlan.wharton.upenn.edu] has joined #gimp
22:47 < mitch_> yes script_fu_run() in script-fu.c
```
mmlTools
=======
(JP audience: please use the main repo mmltools the following I left to show as credit to Fourthline){
### Download the latest version (JP)

* https://fourthline.jp/mabiicco/
* Windows only.


### What is it for?

* To make MML that stays in sync when it is played in Mabinogi.


### What is this program?

* mmlTools is a set of tools for working with Mabinogi MML.
* MabiIcco is a Mabinogi MML editor built on mmlTools.
* Requires Java 17.
* Because it is Java, it also starts on systems other than Windows, as long as you have a JRE and the DLS files.
}

(EN audience please follow below)
### Building and running on Linux

Needs a JDK (17 or newer) and Apache Ant. On Debian/Ubuntu:

```bash
sudo apt install openjdk-21-jdk ant
```

Build `MabiIcco.jar` in the repository root, then start it. It loads `lib/` from next to the jar, so you can start it from any folder.

```bash
ant jar
java -jar MabiIcco.jar
```

* Sound goes through Java Sound's ALSA `default` device, which PipeWire or PulseAudio provides on a normal desktop.
* The Mabinogi instruments come from the game's DLS files (`MSXspirit01.dls` to `MSXspirit05.dls`, in the `mp3` folder of a Mabinogi install, on Windows or under Wine/Proton). Copy them anywhere and pick them on first start with "Select DLS file", or choose "Use the built-in sound source" to use Java's generic instruments instead.
* Settings are saved in `~/.mabiicco.config`.


### MabiIcco

* Supports the piano update. (including octave 0)
* Supports the song part.
* Tempo is set per score, so you don't need to set a tempo in each part.
* Has functions for adjusting the MML. (playing time correction, etc.)
* Makes the score you write (not the MML string) play as close as possible to how Mabinogi plays it! (The goal: never finding out something is wrong only after taking it into Mabinogi.)
* Supports 24 tracks

# Introducktion
First, commands are in two things: local / routes (packages) and global (top-level).

Commands in **`local`**  scope are only for a specific route (package) that you are in.

Commands in **`global`** scope (top-level) can be used everywhere, everymoment.&nbsp;&nbsp;&nbsp;;)

Commands must be unique, because the top-level ones will override the local ones. If the commands are in different routes, it can have a same name, because local commands do not override eachother.

Currently, only **two routes** are open, **`main`** and **`lab`**.

# Commands

## Global commands (can be used everywhere)
```
q, quit, exit      => Exits the shell.
qcls, quitclnscr   => Cleans the screen + Exits the shell.
username, name, nm [-c/-a] [str] => Changes the username.
packages, pkgs     => Lists all packages.
cd [path]     =>  Changes the directory.
ls      =>  Lists items in the directory.
cls     =>  Cleans the screen.
?, help =>  Helps the user by giving information about this shell.
```
***
## Local commands (can only be used by a route)

### Main route commands:
```
/  => A slash.
no_horny, nohorny, anti-horny, antihorny => https://youtube.com/watch?v=lBuKq_eO8Tc
info [-u/-p/-m]                            => Gets user, program, machine info.
echo, print, out [str]                     => Prints the string out.
sudo, linux, macintosh, unix               => 2038 event
bgmusic, background_music, backgroundmusic => Gets the background music's name.
input, in [-f,full/-spl,split]             => Gets user input, then print full or splitted input.
tree [path]                                => Makes the tree of the given path.
open [url/path]                            => Open URL/Path
sound, snd [path]                          => Open songs/sounds (full path).
chr, char, character [int,...]             => Converts integers smaller than 1114111 to Unicode characters.
rd, rand, random [int/float/bytes/complex] => Create random integers, floats, bytes or complex numbers.
ord, ordinal [char,...]                    => Converts characters to its ordinal.
rld, reload                                => Reruns the program by adding a layer.
todo, TODO [todoname: str] [todooptions: str,...] => Makes a todo list (NOT RECOMMENDED)
games, kgames                              => Games in kShell
@[author/curuser, cur_user, cuser]         => Gets the author's name and current user's name.
[custom_func] optional: [ignore, -i, ig/desconly,-d] => Runs the custom defined command.
package, pkg [package_name: str] [-d/package_command] => Runs the description of the package / Runs the command.
lab, experimental, exp [commands/shellchange,-shch,-sc,chshl] => Runs the lab package commands / Change route to **`labs`**.
[builtin_packages]                         => Gets the description of the package.
```
![Europe 2079AD](https://user-images.githubusercontent.com/97712801/175797705-dd149b16-a9a0-445c-a9e1-bf7d3b5cc46e.png)
An alternate universe (by me, of course).
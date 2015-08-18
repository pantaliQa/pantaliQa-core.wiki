An advanced video player.

## input messages
message | values | description
----|----|----
scratch | 0...1  | scratch video
video | file path  | load video file in the player
ms | milliseconds  | set duration in milliseconds of the movie
fps | fps number | set frames per second
loopin | 0...1 | loopin point
loopout | 0...1 | loop out point
play | none | play mode
stop | none | stop the video play
begin | none | restart video

## output messages
message | values | description
----|----|----
end | 1 | end of video reached
totalframe  | N | video file total frame
progress | 0...1 | value to a progress bar
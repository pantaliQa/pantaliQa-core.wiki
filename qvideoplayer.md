An advanced video player.

## input messages
message | values | description | status
----|----|----|----
scratch | 0...1  | scratch video | DONE
video | file path  | load video file in the player | DONE
ms | milliseconds  | set duration in milliseconds of the movie | DONE
fps | fps number | set frames per second | DONE
loopin | 0...1 | loopin point | DONE
loopout | 0...1 | loop out point | DONE
play | none | play mode | DONE
stop | none | stop the video play | DONE
begin | none | restart video | DONE

## output messages
message | values | description | status
----|----|----|----
end | 1 | end of video reached | DONE
totalframe  | N | video file total frame | DONE
progress | 0...1 | value to a progress bar | DONE
You may get an error while running the movie in Linux systems.

 > Warning: Source ID 8 was not found when attempting to remove it
>   GLib.source_remove(self._idle_draw_id)


Solution: Write this in your code while running it:

`import warnings`

`warnings.simplefilter("ignore")`
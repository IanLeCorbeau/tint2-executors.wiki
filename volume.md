![](https://github.com/I-LeCorbeau/tint2-executors/blob/master/.previews/volume.png)&nbsp;&nbsp;&nbsp;&nbsp;![](https://github.com/I-LeCorbeau/tint2-executors/blob/master/.previews/volume_muted.png)

Bash script for volume located [here](https://github.com/I-LeCorbeau/tint2-executors/blob/master/volume)

Sample executor

<pre><code>  
#-------------------------------------
# Executor 4
execp = new
execp_command = ~/.config/tint2/executors/volume
execp_interval = 2
execp_has_icon = 1
execp_cache_icon = 1
execp_continuous = 0
execp_markup = 0
execp_lclick_command = pactl set-sink-mute 0 toggle
execp_rclick_command = 
execp_mclick_command = pactl set-sink-mute 0 toggle
execp_uwheel_command = pactl set-sink-volume 0 +5%
execp_dwheel_command = pactl set-sink-volume 0 -5%
execp_font = Sans 10
execp_font_color = #ffffff 100
execp_padding = 5 0
execp_background_id = 2
execp_centered = 0
execp_icon_w = 24
execp_icon_h = 24  </code></pre>
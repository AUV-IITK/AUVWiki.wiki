## This documentation is still incomplete.

[Pre download models to avoid runtime latency](http://machineawakening.blogspot.in/2015/05/how-to-download-all-gazebo-models.html)

[fix color of dae mesh using blender](http://answers.gazebosim.org/question/12658/texturescolors-problem-large-model-almost-black/)

[Preserving environment variables for roslaunch](https://bitbucket.org/osrf/gazebo/pull-requests/1430/preserve-previous-gazebo_model_path-values/diff)

From [this question's comment thread](http://answers.gazebosim.org/question/1940/problem-with-including-a-model/)
>Ah. Got it. The problem was that I was assuming my_model corresponded to the model name in the model.config file. Instead, as you probably know, it refers to the folder that the model resides in.  

world file should name the folder in which the model.config is, not the model itself.
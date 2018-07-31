### Robotics Toolbox for Python - Update 1 ###
***

This is a 1st update on the '[**old first attempt**](https://github.com/petercorke/robotics-toolbox-python)' at creating an open Python version of Peter Corke's [**Robotics Toolbox for MATLAB<sup>&reg;</sup> (RTB)**](http://petercorke.com/wordpress/toolboxes/robotics-toolbox) &copy; 1993-2018. Although the **Robotics Tool for Python** [repository](https://github.com/petercorke/robotics-toolbox-python) has languished over the past decade, there may still be some interest in its revival; even in its dated and rudimentary form. At this point, there is no intent to morph RTB for Python into another feature rich robot simulation tool extensively dependent on 3rd party packages and libraries. However, it should be noted that the present RTB for Python architecture relies exclusively on the 'pylab' convenience module, a practice not recommended by [Matplotlib](https://matplotlib.org/faq/usage_faq.html#matplotlib-pyplot-and-pylab-how-are-they-related) developers.

The master branch of this repository has not been altered from the forked [master](https://github.com/petercorke/robotics-toolbox-python) branch. The [update1](https://github.com/gedeschaines/robotics-toolbox-python/tree/update1) branch holds latest development version for this RTB for Python update effort. Presently the scope of the update effort is primarily focused on providing a basic graphics animation capability and bringing RTB for Python core functionality up to the level of RTB v9.8.

This Wiki will be used to showcase latest examples of updated RTB for Python utilization and functionality. The examples will be presented as [Jupyter](http://jupyter.org/) notebooks.

***
**NOTE: Since this update effort is being performed on an Ubuntu 14.04 x86_64 Linux platform, there may be compatibility issues with Windows and Mac platforms; specifically with hard-coded file paths in the _robot.py and .octaverc files. Simply modify them in accordance with your platform.**
***

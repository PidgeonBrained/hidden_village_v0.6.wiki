You can change the FPS of the recording for both the [conjecture] phase and the [intuition/insight] phase by changing the value of the variable "fpsUrlParam," (the name comes from a previous team that used a number in the URL to decide the framerate) and saving the change on your local device.

You can find these two values (each phase has a different recording function and therefore FPS value) by entering the src file in the codebase. From there,

For conjecture recording:
   src --> components --> ConjecturePoseMatch --> ConjecturePoseContainer.js
   The statement that must be changed: const fpsUrlParam = ___;

For intuition/insight recording:
   src --> components --> ExperimentalTask.js
   The statement that must be changed: const fpsUrlParam = ___;
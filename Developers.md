## Source maps
Source maps are an effective way to provide debugging symbols for JavaScript code that was generated using a different language. In the case of gputop it would show the original C code with functionality to step-through code within the web debugger. Currently only Firefox and Chrome support source maps however only the latter provides a functional debugger.

### Chrome
To enable source maps in Chrome you must open the Developer tools (Ctrl-Shift+I), go to Settings and check the option under Sources -> "Enable JavaScript source maps".

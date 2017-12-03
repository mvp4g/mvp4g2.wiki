Due to the fact that Mvp4g2 is based on a different technique, some things of Mvp4g are not possible to implement in Mvp4g2. 

**Mvp4g2 is based on APT instead of GWT generators.**

Why do Mvp4g2 use APT?   
GWT 3 will remove the GWT generators feature. Therefore all GWT generators based frameworks will not work anymore with GWT 3 - including Mvp4g!

Using APT instead of GWT generators brings some major changes:
1. APT are triggered during the Java compile step in opposite to GWT generators which is triggered during the GWT compile
2. No replacement-rules, no generate-with-rules, etc.
 
Also, Mvp4g2 should be a small, tiny framework. So, we removed some features of Mvp4g, we think that they aren't be used.   
If you are missing something, feel free to contact ume.

**Feature Comparison**   

| Feature | Mvp4g | Mvp4g2 |
| :--- | :---: | :---: |
| Loader at application start | No | Yes |
| Event bus interface | Yes | Yes |
| Place Management | Yes | Yes |
| Custom Place Management | Yes | Not planned |
| Broadcast events | Yes | No |
| Debug feature | Yes | Yes |
| Filter event feature | Yes | Yes |
| Pass event feature | Yes | Yes |
| onBefore event feature | Yes | Improved |
| view delegate | Possible | Default |
| inject view into presenter | Yes | Yes |
| inject presenter into view | No | Yes |
| support for EventHandler | Yes | Yes |
| Multi module support | Yes | Planned |
| Cycle view feature | Yes | No |


**ToDo: List features**


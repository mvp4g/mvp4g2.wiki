Due to the fact that Mvp4g2 is based on a different technique, some things of Mvp4g are not possible to implement in Mvp4g2. 

**Mvp4g2 is based on APT instead of GWT generators.**

Why do Mvp4g2 use APT?   
GWT 3 will remove the GWT generators feature. Therefore all GWT generators based frameworks will not work anymore with GWT 3 - including Mvp4g!

Using APT instead of GWT generators has some major changes:
1. APT are triggered during the Java compile step in opposite to GWT generators which where triggered during the GWT compile step
2. No replacement-rules, no generate-with-rules, etc.


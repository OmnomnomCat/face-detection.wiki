**Multithread face detection**

Technical description:
C++11 compiler required. First command line parameter should be a path to folder with images. Second (optional) parameter is pool size. Default pool size = 10. Directory path should have quotes (prevent space removing)


# WARNING: Library based on Haar cascade implementation of OpenCV library.Haar cascade supports large images but simultaneous processing of several images may cause overhead of memory and application crash

_Using Gource with CVS projects_

## Using Gource with CVS projects via cvs2cl

[cvs2cl](http://www.red-bean.com/cvs2cl/) is script that converts CVS log output into more useful formats, including XML, which Gource is able to read.

```
cd my-cvs-project
cvs2cl --chrono --stdout --xml -g-q > my-cvs-project.xml
gource my-cvs-project.xml
```


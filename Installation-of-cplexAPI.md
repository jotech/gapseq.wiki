# gapseq with cplex

**gapseq** works best with *cplex* as solver as it is usually faster than *glkp*. The cplex solver is included in the *IBM ILOG CPLEX Optimization Studio*, which is free* for students and academics through the **IBM Academic Initiative** programm ([see here](https://developer.ibm.com/docloud/blog/2019/07/04/cplex-optimization-studio-for-students-and-academics/)). Please follow the installation instructions provided by IBM.

The R-package for the interface between R and the cplex solver can be optained from CRAN ([cplexAPI on CRAN](https://cran.r-project.org/web/packages/cplexAPI/index.html)).

Installation instructions (Linux & MaxOS):

1. Download the package source archive from CRAN: https://cran.r-project.org/web/packages/cplexAPI/index.html
2. Open a terminal and **cd** to the directory of "cplexAPI_1.3.6.tar.gz"
3. Install die R-Package using the following commands:
```
CPLEXDIR=/dir/to/cplex129/cplex # adjust this with the path to your cplex installation
SYSTEM=`ls -d ${CPLEXDIR}/lib/*`
LIBFORMAT=static_pic
CPLEXLIBDIR=${SYSTEM}/${LIBFORMAT}

R CMD INSTALL --configure-args=" \
PKG_CFLAGS='-m64 -fPIC' \
PKG_CPPFLAGS='-I${CPLEXDIR}/include' \
PKG_LIBS='-L${CPLEXLIBDIR} -lcplex -lm -pthread -ldl'" \
cplexAPI_1.3.6.tar.gz
```


*source: https://developer.ibm.com/docloud/blog/2019/07/04/cplex-optimization-studio-for-students-and-academics/
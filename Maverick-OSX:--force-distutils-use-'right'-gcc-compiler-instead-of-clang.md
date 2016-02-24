 a way get around Maverick issue and force distutils use 'right' gcc compiler instead of clang.
```
    make all in WPG root directory

    go to build/tmp/.../cpp/py/

    add in setup.py a line with CC and CXX definitions to macport gcc compier like
    os.environ["CC"] = "/opt/local/bin/gcc-mp-4.7";
    os.environ["CXX"] = "/opt/local/bin/g++-mp-4.7"
```
    modify Makefile to specify unix type compiler (the only suitable compiler options in distutils build_ext), and add a line for copying the library in wpg/:
```
srwlpy.so:
    python setup.py build_ext --verbose --compiler=unix --build-lib='../gcc'
    cp ../gcc/srwlpy.so ../../env/work/srw_python/
    cp ../../env/work/srw_python/srwlpy.so ../../../../../wpg/
    rm -rf build
```
    if exists, delete ../gcc/srwlpy.so library and make it

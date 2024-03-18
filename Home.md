Welcome to the sequanix wiki!


# FAQs


Fresh installation on Fedora 39 within a fresh anaconda environment led to this warning:

    libEGL warning: MESA-LOADER: failed to open iris: ../miniconda3/envs/sequana_tools/bin/../lib/libstdc++.so.6: version `GLIBCXX_3.4.30' not 
    found (required by /usr/lib64/dri/iris_dri.so) (search paths /usr/lib64/dri, suffix _dri)

Although Sequanix works and started, some icons were missing  in the X11  windows

This fixes the warning and missing icons:

    conda install -c conda-forge libstdcxx-ng

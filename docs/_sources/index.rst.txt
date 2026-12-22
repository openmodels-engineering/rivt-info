.. raw:: html

   <div style="display:none">

Home
=================

.. raw:: html

   </div>


.. figure::  _static/img/rivt-finalb.png
   :class: dark-light
   :scale: 20%
   :align: center
   :alt: rivt logo


.. |spaces| unicode:: U+00A0 U+00A0 U+00A0

.. |rivt_logo| image:: _static/img/rivt-finalb.png
   :width: 60px
   :align: middle
   :target: https://pypi.org/project/rivtlib      

.. |rivtdev_logo| image:: _static/img/rvpython.jpg
   :width: 60px
   :align: middle
   :target: https://github.com/rivt-info/rivtStudio/releases/latest

.. |rivttool_logo| image:: _static/img/rivt-tool1.png
   :width: 60px
   :align: middle
   :target: https://rivt.tools

.. |conda_logo| image:: _static/img/conda.png
   :width: 60px
   :align: middle
   :target: https://www.anaconda.com/docs/getting-started/concepts/anaconda-or-miniconda#miniconda

.. |codium_logo| image:: _static/img/codium.png
   :width: 60px
   :align: middle
   :target: <https://vscodium.com/>

.. |git_logo| image:: _static/img/githubsrch.png
   :width: 60px
   :align: middle
   :target: :ref:`GitHub search <search-interface>`

.. |open_logo| image:: _static/img/openmod2.png
   :width: 60px
   :align: middle
   :target:  https://openmodels.engineering 



.. _rivtlib: https://pypi.org/project/rivtlib
.. _rivtlibsrc: https://rivtlib.dev
.. _rivttools: https://github.com/openmodels-engineering/rivttools
.. _openModels: https://openmodels.engineering
.. _Matlab: https://www.mathworks.com/products/matlab.html
.. _Matlab runtime: https://www.mathworks.com/products/compiler/matlab-runtime.html
.. _MathCad: https://www.mathcad.com/
.. _Miniconda: https://www.anaconda.com/docs/getting-started/concepts/anaconda-or-miniconda#miniconda
.. _VSCodium: https://vscodium.com/

----------------------------------

**rivt Program**

---------------------------------


**rivt** is a a portable, standalone desktop program for writing and sharing
engineering documents and their sources. Similar to `Matlab`_ or `MathCad`_ it
processes text, images, tables, equations, functions and scripts into formatted
documents. It is distributed as an open source, cross-platform and portable
self-extractiing zip file. 

**rivt** processes a **rivt file** (.py) and outputs a text, PDF or HTML
document (**doc**). **rivt reports** are organized collections of **rivt docs**.
This user manual is an example of an **HTML report**. Examples of 
**rivt files**, **docs** and **reports** are :ref:`here <rivt-tutor>`.

------------------------------------

**rivt Distribution**

------------------------------------


rivt is distributed as a self-extracting zip file for Windows, macOS and Linux.
The download size is about 1 GB and it expands to about 2 GB after unzipping.

.. table:: 
   :class: v-align-middle
                       
   +-----------------------------------------------------------+---------------------------------+
   | `rivt-win64-2026-12-0a20.exe <https://rivt.download>`_    |     Win64 distribution          |   
   +-----------------------------------------------------------+---------------------------------+
   | `rivt-macos-2026-12-0a20.tar.gz <https://rivt.download>`_ |     macOS distribution          |
   +-----------------------------------------------------------+---------------------------------+
   | `rivt-linux-2026-12-0a20.tar.gz <https://rivt.download>`_ |     Linux distribution          |
   +-----------------------------------------------------------+---------------------------------+

------------------------------------

**rivt Components**

------------------------------------

rivt integrates three open source components, with their extensions and
libraries, to produce a flexible interface for publishing engineering documents
in several formats.  Important libraries and extensions used in the rivt
distributioninclude Numpy, Ipython, tabulate, docutils, rst2pdf, Sphinx-PyData,
ToDo-Highlight and Open-file.  A complete list of libraries and extensions is
here.

.. table:: 
   :class: v-align-middle

   +----------------------------------------+---------------------------------------------------------+
   |    distribution                        |               description                               |
   +----------------------------------------+---------------------------------------------------------+
   | |rivtdev_logo| |spaces| `rivtlib`_     |    rivtlib PyPi package, similar to `Matlab runtime`_   |
   +----------------------------------------+---------------------------------------------------------+
   | |rivtdev_logo| |spaces| `rivtlibsrc`_  |    rivtlib source code                                  |
   +----------------------------------------+---------------------------------------------------------+
   | |rivttool_logo| |spaces| `rivtlibsrc`_ |    rivt repository                                      |
   +----------------------------------------+---------------------------------------------------------+
   | |conda_logo| |spaces| `Miniconda`_     |    Python distribution with engineering libraries       |
   +----------------------------------------+---------------------------------------------------------+
   | |codium_logo| |spaces| `VSCodium`_     |    IDE with rivt profile and extensions                 |
   +----------------------------------------+---------------------------------------------------------+

See the :ref:`FAQ <Licenses>` for details on open source licenses.


------------------------------------------------

**Sharing and Reuse**

-----------------------------------------------

A **rivt project** is a cross-platform folder containing rivt, source and
setting files. It includes sub-folders for **reports**, **handbooks** and
**tools**. A project may contain one or more of each type of folder.  Projects
and files are distributed through cloud databases like **Google Drive** or
repositories like **GitHub** if version and distribution control is needed. 

.. table:: 
   :class: v-align-middle
      
   +-------------------------------------------------------------------------------------------------------------------------+
   | |open_logo| |spaces| `openModels`_ - online Google Drive database of shared models and files ( including **rivt** )     |
   +-------------------------------------------------------------------------------------------------------------------------+
   | |git_logo| |spaces| :ref:`GitHub search <search-interface>` - interface for finding public **rivt projects** on GitHub  |
   +-------------------------------------------------------------------------------------------------------------------------+

Within the **project folder*, the **report folder** produces a text, PDF or HTML
report from one or more **rivt files**. Report files are limited to text, image
and PDF files which provides for more secure and reliable distribution. **rivt
markup** can designate selected sections of a **rivt project** for export and
sharing, preserving privacy for selected report data.

The **handbook folder** organizes rivt files and source topically for direct
inclusion in a **report folder**. The **tool folder** contains standalone Python
tools, typically with a tkinter interface, that connect with rivt through
interchangable files. 

Required folder and file prefixes are in brackets. Underscored folders and their
content are generated by **rivt**. See :ref:`here <complete-folders>` for the
expanded folder structure.

.. code-block:: bash

    [rivt-]Project-Label/             project folder       
         ├── .help/                        rivt help files
         ├── .vscode/                      VSCodium settings - optional
         ├── .git                          git repository - optional
         ├── README.txt                    rivt-generated text report            
         ├── [_rvpublic-Report-Label]/     rivt-generated public project       
         ├── [rvreport-]Report-Label/      report folder                    
            ├── [_published]/                 rivt-generated docs and reports
            ├── [_rstdocs]/                   rivt-generated rst files
            ├── [_rvstor]/                    rivt-generated source files
            ├── [rvsrc]/                      author provided source files
            ├── [reportscript-]Label.py       report generating script
            ├── [rv101-]filename1.py          rivt file
            ├── [rv102-]filename2.py          rivt file       
            └── [rv201-]filename3.py          rivt file     
         ├── [rvhandbk-]Book-Label/        handbook folder              
               ├── [_pdfdocs]/               rivt-generated docs and report
               ├── [_rstdocs]/               rivt-generated rst files
               ├── [_rvstor]/                rivt-generated source files
               ├── [bk1-]chapter name/       chapter folder                 
               ├── [bk2-]chapter name/       chapter folder 
               └── [bk3-]chapter name/       chapter folder
         └── [rvtool-]Tool-Label/         tool set folder              
               ├── tool_launcher.py          interactive launcher
               ├── cat1-tool1/               tool one
               ├── cat2-tool2/               tool two
               └── cat1-tool1/               tool three
               

-----------------------------------------------

**Contact** 

----------------------------------------------- 


**rivt** was developed to :ref:`improve <rvmotivation>` the process of writing
and sharing engineering documents. For questions and comments please email at
questions.comments@openmodels.engineering

.. raw:: html

   <hr>

   <p style="color:rgb(63,177,197);">ver: 1.0.0a20 
    - rivt is currently <i>alpha sofware</i>. Some features are 
   incomplete and the program structure and markup may change.</p>

.. toctree::
   :maxdepth: 1
   :hidden:

   rvA01-overview.rst
   rvB01-api.rst
   rvC01-publish.rst
   rvD01-components.rst
   rvE01-quickref.rst
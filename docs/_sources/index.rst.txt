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
.. _rivttools: https://rivt.tools
.. _openModels: https://openmodels.engineering
.. _Matlab: https://www.mathworks.com/products/matlab.html
.. _Matlab runtime: https://www.mathworks.com/products/compiler/matlab-runtime.html
.. _MathCad: https://www.mathcad.com/
.. _Miniconda: https://www.anaconda.com/docs/getting-started/concepts/anaconda-or-miniconda#miniconda
.. _VSCodium: https://vscodium.com/
.. _Enercalc: https://www.enercalc.com/

----------------------------------

**rivt**

---------------------------------


**rivt** is a portable, standalone desktop distribution for writing and
sharing engineering documents and their sources. It processes text, images,
tables, equations, functions, scripts and forms into formatted documents,
similar to `Matlab`_ , `MathCad`_ and `Enercalc`_. It is distributed as an open
source, cross-platform, portable and self-extractiing zip file. 

**rivt** processes Python **rivt files** (.py) and outputs text, PDF or HTML
documents (**docs**) organized into a **rivt report**.  The user manual you are
reading is an example of an **HTML report**. Other examples of **rivt files**
and their associated **docs** and **reports** are provided :ref:`here
<rivt-tutor>`. Python knowledge is not necessary for **rivt** but it can
extend its capabilites.

------------------------------------

**Distribution**

------------------------------------

**rivt** is distributed as a self-extracting zip file for Windows, macOS and
Linux. The download is a 1 GB file that expands to a 2 GB single folder
distribution.

.. table:: 
   :class: v-align-middle
                       
   +-----------------------------------------------------------+--------------+
   | `rivt-win64-2026-50-0a20.exe <https://rivt.download>`_    |     Win64    |   
   +-----------------------------------------------------------+--------------+
   | `rivt-macos-2026-50-0a20.tar.gz <https://rivt.download>`_ |     macOS    |
   +-----------------------------------------------------------+--------------+
   | `rivt-linux-2026-50-0a20.tar.gz <https://rivt.download>`_ |     Linux    |
   +-----------------------------------------------------------+--------------+

------------------------------------

**Components**

------------------------------------

**rivt** integrates three open source components - **rivtlib, Python** and
**VSCodium** - into a capable runtime and flexible interface. Key libraries and
extensions used in the distribution include Numpy, Matplotlib, Ipython,
tabulate, docutils, rst2pdf, Sphinx-PyData, ToDo-Highlight and Open-file.  A
complete list of libraries and extensions is here.

.. table:: 
   :class: v-align-middle

   +----------------------------------------+---------------------------------------------------------+
   |    distribution                        |               description                               |
   +----------------------------------------+---------------------------------------------------------+
   | |rivtdev_logo| |spaces| `rivtlib`_     |    rivtlib PyPi package, similar to `Matlab runtime`_   |
   +----------------------------------------+---------------------------------------------------------+
   | |rivtdev_logo| |spaces| `rivtlibsrc`_  |    rivtlib source code                                  |
   +----------------------------------------+---------------------------------------------------------+
   | |rivttool_logo| |spaces| `rivttools`_  |    rivt tools                                           |
   +----------------------------------------+---------------------------------------------------------+
   | |conda_logo| |spaces| `Miniconda`_     |    Python distribution with engineering libraries       |
   +----------------------------------------+---------------------------------------------------------+
   | |codium_logo| |spaces| `VSCodium`_     |    IDE with rivt profile and extensions                 |
   +----------------------------------------+---------------------------------------------------------+

See the :ref:`FAQ <Licenses>` for details on open source licenses.


------------------------------------------------

**Sharing and Reuse**

-----------------------------------------------

A **rivt project** is a cross-platform folder containing **rivt**, **source**
and **settings** files. They are ortganized into **report**, **handbook** and
**tool** sub-folders (see below). Projects or sub-folders are distributed
through cloud databases e.g. **Google Drive**, or repositories, e.g. **GitHub**,
if version and distribution control is needed. 

.. table:: 
   :class: v-align-middle
      
   +-------------------------------------------------------------------------------------------------------------------------+
   | |open_logo| |spaces| `openModels`_ - online Google Drive database of shared models and files ( including **rivt** )     |
   +-------------------------------------------------------------------------------------------------------------------------+
   | |git_logo| |spaces| :ref:`GitHub search <search-interface>` - interface for finding public **rivt projects** on GitHub  |
   +-------------------------------------------------------------------------------------------------------------------------+

The **report folder** produces a text, PDF or HTML report from one or more **rivt
files**. Source files are limited to text, image and PDF files which provides a
more secure and reliable distribution. **rivt markup** can designate specific
sections of a **rivt project** for export and open source sharing, thereby
protecting private report data while facilitating sharing of technical content.

The **handbook folder** organizes rivt files into topical chapters for direct
insertion into a **report folder**. 

The **tool folder** contains standalone Python tools, typically with a tkinter
GUI interface, that connect with rivt via file exchange. 

Required folder and file prefixes are in brackets. Content in underscored
folders is generated by **rivt**.  A project may contain one or more of each
type of each folder.  See :ref:`here <complete-folders>` for the expanded folder
structure.

**rivt Folders**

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
            ├── [report_gen-]Label.py      report generating script
            ├── [rv101-]filename1.py          rivt file
            ├── [rv102-]filename2.py          rivt file       
            └── [rv201-]filename3.py          rivt file     
         ├── [rvhandbk-]Book-Label/        handbook folder              
               ├── [_pdfdocs]/                rivt-generated docs and report
               ├── [_rstdocs]/                rivt-generated rst files
               ├── [_rvstor]/                 rivt-generated source files
               ├── [bk1-]chapter name/        chapter folder                 
               ├── [bk2-]chapter name/        chapter folder 
               └── [bk3-]chapter name/        chapter folder
         └── [rvtool-]Tool-Label/          tool set folder              
               ├── tool_launcher.py           interactive launcher
               ├── cat1-tool1/                tool one
               ├── cat2-tool2/                tool two
               └── cat1-tool1/                tool three
               

-----------------------------------------------

**Contact** 

----------------------------------------------- 


**rivt** was developed to :ref:`improve <rvmotivation>` the process of writing
and sharing engineering documents. For questions and comments please email at
questions.comments@openmodels.engineering

.. raw:: html

   <hr>

   <p style="color:rgb(63,177,197);">ver: 2026.50.0a20 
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
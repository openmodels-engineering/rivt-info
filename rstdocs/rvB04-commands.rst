**B.6 | Command Tags**
========================

.. raw:: html

    <hr>
    
.. _command-summary:

**B.6-1** Command Summary
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>


**Command Syntax**

========== =============================================================== =========================
API Scope           Command                                                        Description
========== =============================================================== =========================
rv.R        **| TEXT |** rel file path | type, arg name, output file         :ref:`Text file`
rv.I, V     **| IMAGE |** file name | caption, scale, *num*, date            :ref:`Image file`
rv.I, V     **| IMAGE2 |** file1, file2 | c1,c2,s1,s2, *num*, date           :ref:`Adjacent images`
rv.I, V     **| TABLE |** file name | title,width, header, *num*             :ref:`Table file`    
rv.V        **| VALTABLE |** file name | title, width, *num*                 :ref:`Valtable file`
rv.V        **| FUNCTION |** function name | args, var, type, label          :ref:`Function value`  
rv.T        **| SHELL |** rel file path | os, *wait*                         :ref:`Shell file`
rv.T        **| COPY |** abs src path | rel dest path | file pattern         :ref:`Copy file`
rv.D        **| PUBLISH |** doc title | *txt;pdf;html*                       :ref:`Publish doc`
rv.D        **| ENDNOTES |** file name | *pdfpage*                           :ref:`End notes`
rv.D        **| ATTACHPDF |** file name | *front;back* , title               :ref:`Attach PDF`   
========== =============================================================== =========================

**Command File Paths - Defaults**

================ ===================================== ======
   Command           Typical Relative Paths [1]_        R/W
================ ===================================== ======
\| IMAGE |          **image/file** or **img/file**       R
\| IMAGE2 |         **image/file** or **img/file**       R
\| TABLE |          **data/file** or **dat/file**        R
\| VALTABLE |       **data/file** or **dat/file**        R
\| ATTACHPDF |      **attach/file**                      R
\| SHELL |          **script/file**                      R
\| SCRIPT |         **script/file** [2]_                R/W
\| COPY |               os root                         R/W
\| PUBLISH |        **_published/** [3]_                 W
================ ===================================== ======

.. [1] Paths are relative to the **rvreport-.../** folder
.. [2] Output is typically written to **_rvstor/dat** or **_rvstor/img**   
.. [3] *docs* are written to subdirectories of **rvreport-../_published** for each type

See :ref:`here <report-folders>` for the folder layout. 


.. raw:: html

    <hr>

.. _Text file:

**B.6-2** TEXT
-------------------------------------------------------------------------------- 


The TEXT command executes markdown or inserts code text .
Language types include:

    #. **SPHINX** - evaluate Sphinx reStructuredText 
    #. **RST** - evaluate reStructuredText
    #. **HTML** - evaluate HTML markup 
    #. **latex** - insert formattedLaTeX
    #. **sphinx** - insert Sphinx reStructuredText 
    #. **rst** - insert reStructuredText
    #. **html** - insert HTML markup 
    #. **text** - insert literal text
    #. **boldn** - insert bold text indented n
    #. **italicn** - insert italic text indented n
    #. **python** - insert formatted Python code
    #. **ruby** - insert formatted Ruby code



.. code-block:: text

        Syntax:

    
        Example:


=========== =====================================
API Scope     rv.I
File Types    see above 
Doc Types     text, PDF, HTML
=========== =====================================


.. raw:: html

    <hr>


.. _Image file:

**B.6-3** IMAGE 
-------------------------------------------

The IMAGE and ABSIMAGE commands read a PNG or JPEG file and centers it in the
*doc*. The scale parameter is a decimal fraction of the page width. The caption
may be ommited by using a double hyphen. The *num;non* parameter specifies
whether to assign a figure number. The image path is inserted in the text *doc*
instead of the image.

.. code-block:: text

    Syntax:
        | IMAGE | relative path | caption, scale, num;nonum

    Example:
        | IMAGE | file1.png | Map, 0.5, num

.. code-block:: text

    Syntax:
        | ABSIMAGE | absolute path | caption, scale, num;nonum

    Example:
        | ABSIMAGE | c:/mydir/file1.png | Map, 0.5, num



=========== ==========================
API Scope     rv.V, rv.I, rv.R
File Types    PNG, JPG 
Doc Types     PDF, HTML
=========== ==========================

.. raw:: html

    <hr>

.. _Adjacent images:

**B.6-4** Adjacent images
--------------------------------------------------

 

The IMAGE2 command reads two PNG or JPEG file and places them side by side in
the *doc*. The scale parameters are a decimal fraction of the page width. The
captions may be ommited by using a single hyphen for either or both images. The
*fig;nofig* parameters specify whether to assign a figure number to either or
both images. The image path is inserted in the text *doc* instead
of the image.

.. code-block:: text

    Syntax:
        | IMAGE2 | relative path | cap1, cap2, scale1, scale2, num;nonum, num;nonum

    Example:
        | IMAGE2 | file1.png, file2.png | Map, Photo, .5,.5, num, num

=========== ==========================
API Scope     rv.I, rv.V
File Types    PNG, JPG jenn
Doc Types     PDF, HTML
=========== ==========================

.. raw:: html

    <hr>

.. _Table file:

**B.6-5** Table
------------------------------------------

The TABLE command reads csv, xls, and rst files and outputs formatted tables.
The title may be ommited by inserting a hyphen "-". The width parameter
specifies the maximum character width of a column. The align parameter
specifies the cell justification - left, center, right. The number parameter
specifies whether the table is numbered. For csv files, the head parameter
specifies whether the first row is a column header.


.. topic:: | TABLE |   

    .. code-block:: text

        Syntax:
            | TABLE | rel path | title, max width, rows, l;c;r, head;nohead, num;nonum 

        Example:
            | TABLE | file1.csv | Forces, 30, 0:0, c, nohead, num 

=========== ==========================
API Scope     rv.I, rv.V
File Types    csv, xls, rst
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>


.. _Valtable file:

**B.6-6**  Valtable
------------------------------------------------

The VALTABLE command imports and defines values from a *csv* or *xls* file. 
The file format is:: 

    var = value, unit1, unit2, decimal, label

The path variable is either from *src* or *stored* depending on if the values
were generated by rivtlib or provided by the author. The title parameter is the
table title. A hyphen omits the title. The *rows* parameter specifies the rows
to import. The *num; nonum* parameter specifies whether to assign a table
number to the values table.


.. code-block:: text

    Syntax:
        | VALTABLE | relative path | title, rows, *num;nonum*

    Example:
        If read from the default folder:
        | VALTABLE | newvals.csv | Beam Properties, 1:10, num
        If read from the stored folder:
        | VALTABLE | /stored/vals/vA01-2.csv | Beam Properties, 1-10, num

=========== ==========================
API Scope     rv.V
File Types    .csv, .xls, 
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>

.. _Function value:

**B.6-7** Function
-------------------------------------------

Executes Python functions imported by the PYTHON command. 
Function args are defined and named by the [[ARG]] block. 

.. code-block:: text

    Syntax:
        | FUNCTION | func name, args, return var, type | label

    Example:
        | FUNCTION | bending1, beamprops, result1, str | beam design

=========== ==========================
API Scope     rv.V
File Types    .py
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>


.. _Copy file:

**B.6-8** Copy Files
-------------------------------------------

Copy files using absolute paths. -rvsrc- is an alias for the rvsrc folder.
OS alias may also be used e.g. %USERPROFILE% on Windows.

.. code-block:: text

    Syntax:
        | COPY | abs src path | abs dest path | file name and wildcards
    Example:
        | COPY | -rvsrc-/scripts | %USERPROFILE%/venv1

=========== ==========================
API Scope     rv.T
File Types    *.*
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>
 
.. _Shell file:

**B.6-9** Shell file
-------------------------------------------

**B.4-4** Shell script
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>
    
Runs shell scripts that run external programs. The shell parameters include
specifying the operating system, process control and terminal window control.
The os parameter specifies the terminal type. The wait parameter specifies
whether rivt file processing waits for the script to complete before
continuing. The open parameter specifies whether to keep the shell window open
after execution.

.. topic:: _[[SHELL]] 

    .. code-block:: text
        
        Syntax:
            _[[SHELL]] win;mac;linux,wait; nowait,open; close
            shell command
            ...
            _[[END]]
    
        
        Example:
            _[[SHELL]] win,nowait,open
            dir
            path
            _[[END]]

=========== ==========================
API Scope     Run
Doc Types     text, PDF, HTML
=========== ==========================



The SHELL command runs shell scripts including .cmd, .bat and .sh files. The
*os* parameter specifies the operating system: *win*, *mac* or *linux*. The
*wait; nowait* specifies whether rivt file processing waits for the script to
complete before continuing.

If the *doc* is part of a report and no path is specified, the file is assumed to
be in the default folder */src/run/* . Otherwise the path is specified relative
to the report root (rivt file folder). If the doc is a single doc the file is
read from the rivt file folder.

.. code-block:: text

    Syntax:
        | SHELL | relative file path | file name

    Example:
        | SHELL | rvsrc | sap.cmd

=========== ==========================
API Scope     rv.T
File Types    .cmd, .bat, .sh, .bsh 
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>


.. _Publish doc:

**B.6-10** Publish doc
-------------------------------------------

Publishes a *doc*. 

.. code-block:: text

    Syntax:
        | PUBLISH | ini relative path | rst2pdf, texpdf, tex, hmtl

    Example:
        | PUBLISH | ini relative path | rst2pdf

=========== ==========================
API Scope     rv.D
File Types    tex, html, text, pdf
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>

.. _Attach PDF:

**B.6-11** Attach PDF
-------------------------------------------

Appends or prepends a PDF file to the *doc*. The title parameter generates an
Appendix cover page with the specified title. A "-" omits the over page. For
HTML *docs* the file is inserted as a donwload link.

.. topic:: | ATTACHPDF |

    .. code-block:: text

        Syntax:``
            | ATTACHPDF | relative path | front;back, title
  
        Example:
            | ATTACHPDF | relative path | front;back, title


=========== ==========================
API Scope     rv.D
File Types    tex, html, text, pdf
Doc Types     text, PDF, HTML
=========== ==========================

.. raw:: html

    <hr>

.. _End notes:


**B.6-12** End Notes
-------------------------------------------

.. topic:: | ENDNOTES |

    .. code-block:: text

        Syntax:``
            | ENDNOTES | relative path | pdfpage
  
        Example:
            | ENDNOTES | relative path | pdfpage

=========== ==========================
API Scope     rv.D
File Types    tex, html, text, pdf
Doc Types     text, PDF, HTML
=========== ==========================
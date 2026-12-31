**E.1 | Quick Ref**
=========================== 

.. raw:: html

    <hr>

.. _API Summary:

**E.1-1** API Summary
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>

**API methods**

================= =============== =============================
API Function         Name             Purpose
================= =============== =============================
**rv.R** (rvS)         Run          Run scripts and markup
**rv.I** (rvS)         Insert       Insert static sources 
**rv.V** (rvS)         Values       Calculate vals and values
**rv.T** (rvS)         Tasks        Shell commands and files
**rv.D** (rvS)         Doc          Publish docs 
**rv.S; X** (rvS)    Skip; Exit     Skip section or exit 
================= =============== =============================

where **rS** is a *rivt string*. The first line of a *rivt string* (rS)
is the :term:`header substring`.

**Section Headers**

.. code-block:: python

    rv._("""Section Label 

        Default header follwed by content text and rivt markup, 
        indented four spaces.
        
        """)

    rv._("""Section Label | mkpub,mkcon,mkpage | optional parameters

        Header settings that modify section behavior.
        
        """)


The parameters following the section label in the *header substring* change the
section behavior. 

.. code-block:: text

    mkpublic  | write section to the public report
    pdfpage   | start new page
    secmerge  | merge section with previous section
    
    The defaults when no parameters are specified are:

    section is private
    new section is started 
    new section continuous on same page

Note: that new page section breaks can be specified for the entire *doc* in the 
docsettings.ini file. 


.. raw:: html

    <hr>


**E.1-2** Tags
--------------------------------------------------------------------------------

 
.. raw:: html

    <hr>
 
**Format a line of text**

========== ==================================================== =============================
API Scope             Line Tag                                      Description 
========== ==================================================== =============================
rv.I,T                 text \*word word\* text                      italicize words  
rv.I,T                 text \*\*word word\*\* text                  bold words   
rv.I,T                 text **_[D] label, filename |** text       :ref:`Download link`
rv.I,T                 text **_[G] glossary term |** text         :ref:`Term link`
rv.I,T                 text **_[S] label, section |** text        :ref:`Section link`
rv.I,T                 text **_[U] label, url |** text            :ref:`URL link`
rv.I,T                 text **_[R]**                              :ref:`Right justify` 
rv.I,T                 text **_[B]**                              :ref:`Bold text` 
rv.I,T                 text **_[C]**                              :ref:`Bold center text` 
rv.I,V                **title _[T]**                              :ref:`Number table`
rv.I,V                 text **_[N]** text                         :ref:`Endnote number`    
rv.I,V     **ASCII ASCII math _[M]** description                  :ref:`ASCII math` 
rv.I,V           **LaTeX math _[L]** description                  :ref:`LaTeX math` 
rv.I,V                 text **_[V] var_name |** text              :ref:`Substitute value`
all                     **##** text                               nonprinting comment
========== ==================================================== =============================


.. raw:: html

    <hr>

.. _Commands-list:

**E.1-2** Commands
--------------------------------------------------------------------------------

.. raw:: html

    <hr>

**Read and format files**

========== =============================================================== ========================
API Scope           Command                                                        Description
========== =============================================================== ========================
rv.I        **| TEXT |** file name | type                                    :ref:`Text file`
rv.I, V     **| IMAGE |** file name | caption, scale, num;--, time;--        :ref:`Image file`
rv.I, V     **| IMAGE2 |** file1, file2 | c1,c2,s1,s2,n1,n2                  :ref:`Adjacent images`
rv.I, V     **| TABLE |** file name | title, width, head;--, num;--          :ref:`Table file`    
rv.V        **| VALTABLE |** file name | title, width, num;--                :ref:`Valtable file`
rv.V        **| FUNCTION |** function name | args, var, type, label          :ref:`Function value`  
rv.T        **| COPY |** abs src path | abs dest path | file pattern         :ref:`Copy file`
rv.T        **| SHELL |** abs file path | mac;win;linux, wait;--             :ref:`Shell file`
rv.D        **| PUBLISH |** doc title | type                                 :ref:`Publish doc` 
rv.D        **| ENDNOTES |** doc title | type                                :ref:`End notes` 
rv.D        **| ATTACHPDF |** file name | front;back, title                  :ref:`Attach PDF`   
========== =============================================================== ========================

**Command File Paths**

================ ===================================== ======
   Command           Default Path [1]                   R/W
================ ===================================== ======
\| TEXT |           **/rvsrc/ or /_rvstor/**  [2]        R 
\| IMAGE |          **/rvsrc/ or /_rvstor/**             R
\| IMAGE2 |         **/rvsrc/ or /_rvstor/**             R
\| TABLE |          **/rvsrc/ or /_rvstor/**             R
\| VALTABLE |       **/rvsrc/ or /_rvstor/**             R
\| ATTACHPDF |      **/rvrsrc/attach/**                  R
\| COPY |               os root                          R
\| SHELL |              os root                          R
\| PUBLISH |        **/_published/**          [3]        W
================ ===================================== ======

[1] Paths may be extended from defaults
[2] Path is inferred from the leading folder e.g. data/filename or dat/filename
[3] *docs* are written to type subdirectory of **_published**


.. raw:: html

    <hr>

.. _Line-Tags:


.. _assignment-summary:

**E.1-4** Assignments
---------------------------------------------------------------------------

.. raw:: html

    <hr>

**Assign rval and vals**

========== =============================================================== ==============================
API Scope           Command                                                        Description
========== =============================================================== ==============================
rv.V         a **[=]** 10 * 12.2                                            :ref:`Define value`
rv.V         a **[IS]** 1*IN  | unit1, unit2, decimal | label               :ref:`Define rval`
rv.V         c **[CALC]** expression | unit1, unit2, decimal | label        :ref:`Calc rval`
rv.V         c **[EVAL]** func(x,y) | unit1, unit2, decimal | label         :ref:`Evaluate rval`
rv.V         a **[<]** c | unit, decimal, text1, text2 | label              :ref:`Compare rval`
rv.R         a **[rv2v]** b                                                 :ref:`Convert rval`
========== =============================================================== ==============================

.. raw:: html

    <hr>

.. _project-folders-summary:

**E.1-5** Project Folder
--------------------------------------------------------------------------------

.. raw:: html

    <hr>


.. code-block:: bash

    [rivt-]project-Label/             project folder       
        ├── .help/                        help files
        ├── .vscode/                      optional VSCode settings
        ├── .git                          optional git repository
        ├── README.txt                    rivt-generated text report                  
        ├── [_rvpublic-reptname]/         rivt-generated public files
            ├── rvsrc/                        author source files          
            ├── rv-101-filename1.py           public rivt file
            ├── rv-102-filename2.py           public rivt file       
            ├── rv-201-filename3.py           public rivt file          
             ...
        ├── [rvreport-reptname]/          report folder
            ├── docsettings.ini               doc settings
            ├── [rivt-report]-1.py            report generating script
            ├── [rv101-]filename1.py          rivt file
            ├── [rv102-]filename2.py          rivt file       
            ├── [rv201-]filename3.py          rivt file          
                ...
            ├── [rvsrc]/                      author provided files and folders        
                ├── [data]/                         tables    
                    └── steel-vals.csv    
                ├── [downloads]/                    files to download      
                    └── conc-vals.txt 
                ├── [img]/                          images              
                    ├── favicon.png    
                    ├── covlogo1.png    
                    ├── runlogo1.png
                    ├── fig1.png
                    └── fig2.jpg                   
                ├── [scripts]/                      scripts
                    ├── beam1.py    
                    └── text.rst                                                                
                ├── tools/                          OS shell commands               
                    └── opensees.sh                                          
            ├── [_rvstor]/                   rivt-generated source files
                ├── [logs]/                          log files
                    ├── rv101-log.txt
                    └── rv102-log.txt
                ├── [sect]/                          sections not printed                    
                    ├── rv202-5d.txt  
                    ├── rv103-4t.txt                         
                    └── rv301-2r.txt               
                ├── [temp]/                          temp files
                    └── rv101-label3.tex
                ├── output.dat
                ├── v101-2.csv
                └── v102-3.csv         
            ├── [_published]/               rivt-published docs and reports
                ├── [docs]/                          html docs
                    ├── html auxiliary folders    
                    ├── index.html
                    ├── rv101-filename1.html      
                    ├── rv102-filename2.html                      
                    ├── rv201-filename3.html                        
                        ...     
                ├── [pdfdocs]/                       pdf docs
                    ├── pdf auxiliary folders     
                    ├── report-title.pdf
                    ├── rv101-filename1.pdf             
                    ├── rv102-filename1.pdf             
                    ├── rv201-filename3.pdf 
                        ...  
                └── [txtdocs]/                       text docs
                    ├── report-title.txt
                    ├── rv101-filename1.txt              
                    ├── rv102-filename1.txt             
                    ├── rv201-filename3.txt 
                        ...
            └── [_rstdocs]/                    rivt-generated rst files
                ├── _downloads/                    
                ├── _static/                                                       
                ├── rv101-filename1.rst            
                ├── rv102-filename2.rst                          
                ├── rv201-filename3.rst          
                    ...
        ├── [rvhandbk-]book-Label/             rivt handbook folder              
            ├── [_rstdocs]/                        rivt-generated rst files
                ├── _downloads/                    
                ├── _static/                                                       
                ├── rv101-filename1.rst            
                ├── rv102-filename2.rst                          
                ├── rv201-filename3.rst          
                  ...
            ├── [_txtdocs]/                        txt docs and handbook report
                ├── pdf auxiliary folders     
                ├── report-title.txt
                ├── rv101-filename1.txt             
                ├── rv102-filename1.txt             
                ├── rv201-filename3.txt
                  ...        
            ├── [_pdfdocs]/                        pdf docs and handbook report
                ├── pdf auxiliary folders     
                ├── report-title.pdf
                ├── rv101-filename1.pdf             
                ├── rv102-filename1.pdf             
                ├── rv201-filename3.pdf
                  ...
            └── [_rvstor]/                         rivt-generated source files
                ├── [logs]/                           log files
                    ├── rv101-log.txt
                    └── rv102-log.txt
                ├── [sect]/                           sections not printed                    
                    ├── rv202-5d.txt  
                    ├── rv103-4t.txt                         
                    └── rv301-2r.txt               
                ├── [temp]/                           temp files
                    └── rv101-label3.tex
                ├── [vals]/                           values files
                    ├── v101-2.csv
                    └── v102-3.csv         
                └── output.dat 
            ├── [bk1-]folder name                  handbook chapter folder
                ├── [rv001-]filename1.py              rivt file       
                ├── [downloads]/                      files to download      
                    └── conc-vals.txt 
                ├── [img]/                            page layout images              
                    ├── favicon.png    
                    ├── covlogo1.png    
                    ├── runlogo1.png
                    └── fig1.png
                ├── [data]/                           tables and values    
                    └── steel-vals.csv              
                    ├── v101-2.csv
                    └── v102-3.csv         
                ├── [scripts]/                        scripts
                    ├── beam1.py    
                    └── text.rst  
                └── tools/                            OS shell commands               
                    └── opensees.sh                           
            ├── [bk2-]folder name                  handbook chapter folder
                    ...        
            └── [bk3-]folder name                  handbook chapter folder
                    ...

.. raw:: html

    <hr>

.. _unit-definitions:

**E.1-6** Unit Definitions
--------------------------------------------------------------------------------

.. raw:: html

    <hr>

.. code-block:: python

    # standard SI units ==== DO NOT MODIFY BETWEEN DOUBLE LINES  ============
    #
    # temperature - relative degree, not offset
    K = new_unit("K", 0, "kelvin")
    CELSIUS = new_unit("deg C", K, "degree Celsius")
    FAHR = new_unit("degF", K * 9.0 / 5, "degree Fahrenheit")
    # time
    sec = S = new_unit("sec", 0, "second")
    HZ = new_unit("Hz", 1 / S, "hertz")
    # length
    m = M = new_unit("m", 0, "meter")
    nm = new_unit("nm", 10**-9 * M, "nanometer")
    um = new_unit("um", 10**-6 * M, "micrometer")
    mm = new_unit("mm", 10**-3 * M, "millimeter")
    cm = new_unit("cm", 10**-2 * M, "centimeter")
    dm = new_unit("dm", 10**-1 * M, "decimeter")
    # mass
    kg = KG = new_unit("kg", 0, "kilogram")
    gram = new_unit("gram", 10**-3 * KG, "gram")
    rad = new_unit("rad", M / M, "radian")
    sr = new_unit("sr", M**2 / M**2, "steradian")
    mol = new_unit("mol", 0, "mole")
    # force
    N = new_unit("N", M * KG / S**2, "newton")
    cd = new_unit("cd", 0, "candela")
    lm = new_unit("lm", cd * sr, "lumen")
    lx = new_unit("lx", lm / M**2, "lux")
    # charge
    J = new_unit("J", N * M, "joule")
    W = new_unit("W", J / S, "watt")
    A = new_unit("A", 0, "ampere")
    mA = new_unit("mA", 10**-3 * A, "milliampere")
    C = new_unit("C", S * A, "coulomb")
    VO = new_unit("V", W / A, "volt")
    F = new_unit("F", C / VO, "farad")
    OHM = new_unit("ohm", VO / A, "ohm")
    SIEMENS = new_unit("siemens", A / VO, "siemens")
    WB = new_unit("Wb", VO * SIEMENS, "weber")
    TS = new_unit("TS", WB / M**2, "tesla")
    HENRY = new_unit("H", WB / A, "henry")
    #
    #
    # ============  DO NOT MODIFY FILE ABOVE THIS LINE  ===========================
    #
    # --------------------------------------------------- metric
    #
    g = new_unit("G", 9.80665 * M / S**2, "gravity acceleration")
    # pressure
    PA = new_unit("PA", N / M**2, "pascal")
    MPA = new_unit("MPA", PA * (10**6), "megapascals")
    kPA = new_unit("kPA", PA * (10**3), "kilopascals")
    # force
    kN = new_unit("kN", N * (10**3), "kilonewton")
    MN = new_unit("MN", N * (10**6), "meganewton")
    km = new_unit("km", M * (10**3), "kilometer")
    kN_m = new_unit("kN/m", kN / M, "kilonewton per meter")
    kN_cm = new_unit("kN/cm", kN / cm, "kilonewton per centimeter")
    kN_m2 = new_unit("kN/m^2", kN / M^2, "kilonewton per square meter")
    kN_cm2 = new_unit("kN/cm^2", kN / (cm**2), "kilonewton per square centimeter")
    mkN = new_unit("m-kN", (kN * M), "meter-kilonewton")
    # area
    m2 = new_unit("m^2", (m**2), "square meter")
    mm2 = new_unit("mm^2", (mm**2), "square millimeter")
    cm2 = new_unit("cm^2", (cm**2), "square centimeter")
    # volume
    cm3 = new_unit("cm^3", (cm**3), "cubic centimeter")
    cm4 = new_unit("cm^4", (cm**4), "cm to fourth power")
    # density
    kg_m3 = new_unit("kg/m^3", KG / (M**3), "kilogram per cubic meter")
    kN_m3 = new_unit("kN/m^3", kN / (M**3), "kilonewton per cubic meter")
    #
    # ------------------------------------------------- imperial
    #
    # length
    inch = new_unit("inch", M / 39.370079, "inch")
    ft = new_unit("ft", M / 3.2808399, "foot")
    miles = new_unit("miles", ft * 5280, "miles")
    # mass
    lbm = new_unit("lbm", KG / 2.2046226, "pound-mass")
    # force
    lbf = new_unit("lbf", 4.4482216 * N, "pound-force")
    kips = new_unit("kips", lbf * 1000.0, "kilopound")
    ftkips = new_unit("ft-kips", ft * lbf * 1000.0, "foot-kips")
    inkips = new_unit("in-kips", inch * lbf * 1000.0, "inch-kips")
    kips_in = new_unit("kips/in", kips / inch, "kips per inch")
    kips_ft = new_unit("kips/ft", kips / ft, "kips per foot")
    lbf_in = new_unit("lbf/in", lbf / inch, "pounds per inch")
    lbf_ft = new_unit("lbf/ft", lbf / ft, "pounds per foot")
    # area
    ft2 = new_unit("ft^2", ft**2, "square feet")
    in2 = new_unit("in^2", inch**2, "square inches")
    in3 = new_unit("in^3", inch**3, "cubic inches")
    in4 = new_unit("in^4", inch**4, "inches to fourth")
    # pressure
    lbf_ft2 = new_unit("lbf/ft^2", lbf / ft**2, "pounds per square foot")
    lbf_in2 = new_unit("lbf/in^2", lbf / inch**2, "pounds per square inch")
    kips_ft2 = new_unit("kips/ft^2", kips / ft**2, "kips per square foot")
    kips_in2 = new_unit("kips/in^2", kips / inch**2, "kips per square inch")
    # density
    kips_in3 = new_unit("kips/in^3", kips / inch**3, "pounds per cubic inch")
    lbf_in3 = new_unit("lbf/in^3", lbf / inch**3, "pounds per cubic inch")
    lbf_ft3 = new_unit("lbf/ft^3", lbf / ft**3, "pounds per cubic ft")
    # time
    hr = new_unit("hr", 60 * 60 * sec, "hours")
    # velocity
    miles_hr = new_unit("miles/hr", miles / hr, "miles per hour")
    ft_sec = new_unit("ft/sec", ft / sec, "feet per second")



.. toctree::
    :maxdepth: 1
    :hidden:

    rvE02-terms.rst
    rvE03-faq.rst

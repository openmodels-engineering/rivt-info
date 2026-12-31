**B.5 | Value Assignments**
===========================


.. _assign-summary:

**B.5-1** Assign Summary
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>


Assignments compute values and vals. *rivt vals* have dual units, fixed decimals
places and references.

**Assign rvals and vals**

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

To omit evaluation of a second unit use a double dash (--).

.. _Define value:

**B.5-2** Define Val | **[I=]**
-------------------------------------------

Defines a value.

The stored values can read and defined in other rivt files using the VALUES
command.

.. code-block:: text

    Syntax:
        b [=] 20/3.3
        c [=] b/4

=========== ==========================
API Scope     rv.V
File Types    --
Doc Types     text, PDF, HTML
=========== ==========================


.. _Define rval:

**B.5-2** Define rVal | **[IS]**
-------------------------------------------

Defines a rivt val and writes it to the file *vdocnum-s.csv* where *num* is the 
*docnumber* and *s* is the section number. The file is written to the folder
*stored/vals* unless *singledocB* is set to *True* in the comment variable.

The stored values can read and defined in other rivt files using the VALUES
command.

.. code-block:: text

    Syntax:
        c [IS] 5*unit | unit1, unit2, decimals | label, *num,nonum*

    Example:
        D_1 [IS] 10*IN | IN, M, 3 | beam depth, num
  
=========== ==========================
API Scope     rv.V
File Types    .csv
Doc Types     text, PDF, HTML
=========== ==========================


.. _Calc rval:

**B.5-3** Expression Values | **[CALC]**
-------------------------------------------

Assigns a value to an equation and writes the values to a file *vdocnum-s.csv*
where *num* is the *doc number* and *s* is the section number. The file is
written to the folder *stored/vals* unless *rv single doc* is set to *True* 
in which case values are stored in the rivt file folder (root).

The label is a reference printed with the equation. The units specify the
result expressed in two different units. The integer specifies the number of
places after the decimals.

.. code-block:: text

    Syntax:
        b <=: a * 10*FT | unit1, unit2, decimals | label, num;nonum

    Example:
        b_1 <=: E_1 * 12.1*IN^2 | KIP, KN, 2 | Std. 123, num


=========== ==========================
API Scope     rv.V
File Types    .csv
Doc Types     text, PDF, HTML
=========== ==========================


.. _Evaluate rval:

**B.5-4** Function  | **[EVAL]**
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>

Assigns a value to an equation and writes the values to a file *vdocnum-s.csv*
where *num* is the *doc number* and *s* is the section number. The file is
written to the folder *stored/vals* unless *rv single doc* is set to *True* 
in which case values are stored in the rivt file folder (root).

The label is a reference printed with the equation. The units specify the
result expressed in two different units. The integer specifies the number of
places after the decimals.

.. code-block:: text

    Syntax:
        c :=: function name() | unit1, unit2, decimals | label, num;nonum

    Example:

        c_1 :=: func1(a,b) | KIP, KN, 2 | ACI 318-19 Table 22.5.5.1, num 


=========== ==========================
API Scope     rv.V
File Types    .csv
Doc Types     text, PDF, HTML
=========== ==========================


.. _Compare rval:

**B.5-5** Compare Values | **[<]**
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>


Format to text1 if comparison is true and text2 if false. 

Comparison operators:

.. code-block:: text

    ==	  Equal	x == y	
    !=	  Not equal	x != y	
    >	  Greater than	x > y	
    <	  Less than	x < y	
    >=	  Greater than or equal to x >= y	
    <=	  Less than or equal to x <= y

.. topic:: <> 

    .. code-block:: text

        Syntax:  
            a < b | unit, decimal, text1, text2
        
        Example:
           a < b | ft, 2, OK, NOT OK
  
=========== ==========================
API Scope     rv.V
Doc Types     text, PDF, HTML
=========== ==========================

.. _Convert rval:

**B.5-6** Convert rval  | **[rv2v]**
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>

Converts rval to a value.

.. code-block:: text

    Syntax:
        a [rv2v] b 

    Example:

        c_1 [rv2v] x


=========== ==========================
API Scope     rv.V
File Types    .csv
Doc Types     text, PDF, HTML
=========== ==========================
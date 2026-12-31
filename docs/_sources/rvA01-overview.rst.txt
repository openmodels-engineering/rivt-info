**A.1 | Start**
================================================================================

.. raw:: html

    <hr>

.. _rivt-overview:


**A.1-1** Overview
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>

rivt is an open source project for writing and sharing engineering
calculation documents. It runs on the Windows, Linux and macOS platforms.

The basic componnent of rivt is a rivt file - a Python file (.py) that
incorporates **rivt markup**. A rivt file (.py) uses rivt markup to organize
text, calculations, images, code and other software output into a **rivt doc**.
A **doc** is a formatted text, HTML or PDF document, published from the same rivt
file.

rivt markup is embedded in a triple quoted string as the argument to each rivt
API. The API is a small collection of Python methods that format and process
static and dynamic content. By treating **rivt markup** essentially as an
elaborate Python docstring language, all of the tools for writing and processing
Python become avaliable to the rivt workflow without having to leave or learn
Python.

**rivt projects** are organized in a **project folder** that provides a
replicable format for organizing and editing a wide variety of file types for
reports, handbooks and tools. The file and folder structure is designed to
facilitate sharing [1]_.

The entire rivt project or its subfolders of reports, handbooks and tools may be
shared and distributed as zip files through any cloud storage service. Examples
are searchable at `openmodels.info <https://www.openmodels.info>` and on
:ref:`GitHub <search-interface>`.

The :ref:`tutorial <rivt-tutor>` provides an example :ref:`rivt file
<example-file>` with its associated :ref:`text <text-doc>`, :ref:`PDF
<pdf-doc>`, and :ref:`HTML <html-doc>` docs. 

.. note::

   rivt is consistent with standdard Python practise and uses spaces (not tabs)
   for indentation. rivt indentation is 4 spaces for readability.

.. [1] *rivt* includes provisions for selectively exporting *rivt file*
    sections to a *public rivt folder* intended for open-source distribution.

.. raw:: html

    <hr>

.. _rvmotivation:
 
**A.1-2** Motivation
-------------------------------------------------------------------------------- 

.. raw:: html

    <hr>

Most engineering calculation documents are not fundamentally unique. The basic
equations and methods are similar across many projects.  When documents are
shared it reduces repetitive writing and checking and allows for new ideas to
proliferate.

Freely sharing and resuing engineering documents has been a challenge because
they are complex, and because commercial software does not support document
modification without buying the original or latest program. The commercial
market has developed a number of capable programs but they come with barriers to
sharing and reuse that include:

- incompatible documents between different programs
- costly software updates and forward incompatiblity 
- limited platform availability
- limited or no version control
- limited or no report generation
- limited or no collaboration

The table below summarizes and compares established programs that *rivt* is
designed to complement or replace.

.. rst-class:: center

**Software Comparison (commercial programs in italics)**

============= ============ ========= ======== ========== =========== ========== ========= ============= ===========
Program       Reprt [2]_   Ver [3]_  Txt [4]_  Priv [5]_  Unts [6]_  Comp [7]_  C-P [8]_   Coll [9]_     Pub [10]_
============= ============ ========= ======== ========== =========== ========== ========= ============= ===========
*Matlab*         no           no         no     no        no           no         no        no            yes
*Mathcad*        no           no         no     no        no           no         no        no            no
*Mathematica*    no           no         no     no        no           no         no        no            yes
*Cloud SaaS*    limited       no         no     no        no           no         yes      limited       limited
*Excel*         limited       no         no     no        no           yes        no        yes           yes
Jupyter          no           no         no     no        no           yes        yes       yes           yes
Quarto           yes          yes        no     no        no           no         yes       yes           yes
**rivt**        **yes**     **yes**   **yes**  **yes**    **yes**     **yes**    **yes**   **yes**       **yes**  
============= ============ ========= ======== ========== =========== ========== ========= ============= ===========

.. [2] Report generation.
.. [3] Native version control.
.. [4] Plain text input and output.
.. [5] Integrated control of private/public content.
.. [6] Integrated dual unit calculation.
.. [7] Forward and backward compatibility.
.. [8] Cross-platform distribution.
.. [9] Integrated collaboration.
.. [10] Text, PDF, and HTML documents from the same input files.

Use cases for *rivt* include:

A. publishing reusable engineering documents that are easier to write, edit and 
   maintain compared to other widely used programs like LaTeX, Excel, or Word.

B. publishing documents that need to isolate private information 
   prior to source sharing.

D. functioning as a software interface and post processor.

C. implementing AI tools to write and check engineering documents.

Document types that rivt might publish include:

#. internal communications
#. research documentation
#. government permits
#. technical reports
#. funding applications
#. presentation materials
#. homework

*rivt* may not be the best fit for everyuse case. `Quarto <https://quarto.org/>`_ 
is likely a better fit for static documents with highly specific format requirements 
including journal articles and books. For interactive calculation documents 
that do not need organized report output or separation of private and public 
sections, `Jupyter Notebooks <https://jupyter.org/>`_ may be a better tool.

.. toctree::
    :maxdepth: 1
    :hidden:

    rvA02-run.rst 
    rvA03-tutor.rst
    rvA04-exfile.rst
    rvA05-txtdoc.rst
    rvA06-htmldoc.rst
    rvA07-pdfdoc.rst

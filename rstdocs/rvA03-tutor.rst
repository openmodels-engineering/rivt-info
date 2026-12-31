**A.3 | Tutorial**
=========================


.. raw:: html

    <hr>

.. _rivt-tutor:

**A.3-1** Tutorial - Example 1
-----------------------------------------------

.. raw:: html

    <hr>

*rivt files* can be created from scratch as a *.py* file or by making a copy
and editing an existing rivt file. The rivt file contents for this example are
shown in the dropdowns. The complete file is :ref:`here <example-file>`.

Unit definitions are :ref:`here <unit-definitions>`. New units may be defined
by the *add-units.py* file in the *rvsrc/scripts* folder.

Any API can be used any number of times and in any order, except for rv.D(r)
which is the last API. It stops file processing and triggers a doc output with
the **| PUBLISH |** command.

.. dropdown::  [ 1 ] Start with the import statement and optional settings

    Following the import statement, comment settings may be added if defaults
    need to be changed. In addition, triple quoted comments can be added
    between API methods. They are not indented and are not part of the doc.
                
    .. code-block:: python

        #! python3
        """This example illustrates a report with a single rivt file. See the tutorial
        at https://www.rivt.info for additional information.  Examples that illustrate
        additional features and tools may be downloaded at http://openModels.engineering:

        1. rivt-example-01 (this file) illustrates:
            - Run API - executes scripts
            - Insert API - inserts static text and images
            - Values API - evalates rivt variables, equations and functions
            - Doc API - formats and publishes the rivt doc
            - rivt commands and tags
            - Images and tables
            - Url links and footnotes
            - Metadata and layout settings
            - Publishing
            - rivt Help - with cursor in rivt markup press alt-p
            - Navigation - section folding and runtime cells (ctrl-alt-c)
            - Non-printing comments

        2. rivt-example-02 includes reports from multiple docs and rv.T() tasks

        3. rivt-example-03 includes the use of rivt handbooks

        4. rivt-example-04 includes the use of rivt tools

        Use ctrl+leftclick to navigate url links.  Use alt+p followed by enter to open
        the filename under the cursor. Alternatively right click on file name and select
        Open File Under Cursor and then enter to select file in command pallete.

        """

        import rivtlib.rvapi as rv

        # A rivt file is a .py file beginning with the rivtlib import statement.
        # It is followed by comment settings where they differ from (defaults).

        # rv set_width = 80  ; character width of text output (80)
        # rv no_tag = true ; if false, the API type is added to the section number (true)

        # rivt API methods follow in any order or frequency with a single rv.D() method
        # at the end that generates a publication.

.. dropdown:: [ 2 ] - Add an API method - rv.I() Insert

    See :ref:`API methods <rivt-api>` for an overview of  rivt strings including
    headers and content.  This section includes line :ref:`tags <line summary>`. 
    
    .. code-block:: python

        rv.I("""Overview

            The rv.I() API inserts static resources including text, equations and
            images. 

            This example calculates the maximum stress and deflection in a simply
            supported, uniformly loaded beam _[N] .  It is organized in sections with
            the section title provided in the API header. 
            
            When cell labels are inserted with ctrl+alt+C (cursor in the section title),
            the navigation panel to the left is populated and can be used to navigate
            and incrementally run sections of the file during development. Sections can
            be folded using buttons on the action bar at the bottom of the screen. 
            
            The file may be published as a text, PDF or HTML doc by changing the doc
            type in the Doc API - rv.D() located at the end of the file.

            Load factors from ASCE 7-05 are used in the calculation _[N] . 

            Load Effects _[T]
            ============= ================================================
            Equation No.    Load Combination
            ============= ================================================
            16-1           1.4(D+F)
            16-2           1.2(D+F+T) + 1.6(L+H) + 0.5(Lr or S or R)
            16-3           1.2(D+F+T) + 1.6(Lr or S or R) + (f1L or 0.8W)
            ============= ================================================

            ## rivt provides interactive help. With the cursor on a rivt markup word 
            ## pressing alt-P or right click and "Open file under cursor" provides a 
            ## Command Pallet option to open the specific rivt help file. Any
            ## file name in a command or a reference - ref - can be opened this
            ## way. Comment lines with double hashes do not appear in the doc. 

        """)

.. dropdown:: [ 3 ]  Add another API method - rv.V() rVals
    
    This section includes rval assignments and file commands. See 
    :ref:`commands <command-summary>` and 
    :ref: `assignments <assignment-summary>`` for summaries.

    .. code-block:: python

        # %% rv.V("""Loads and Geometry
        rv.V("""Loads and Geometry 
            
            The rv.V() API evaluates rivt values, equations and functions. 
            
            The IS assignment defines variable values with units and formatting.
            Variable naming conventions use an underscore_number (subscript) to
            maintain unique variables. Units with underscore signify denominators. For
            built-ins click on - units -. 
            
            When variable definitions are grouped they are formatted into a doc table.

            Define Unit Loads _[T]
            D_1 [IS] 3.8 * lbf_ft2 | lbf_ft2, kPA, 2 | joists DL         
            D_2 [IS] 2.1 * lbf_ft2 | lbf_ft2, kPA, 2 | plywood DL          
            D_3 [IS] 10.0 * lbf_ft2 | lbf_ft2, kPA, 2 | partitions DL       
            D_4 [IS] 2 * 1.5 * kip_ft | kip_ft, kN_m, 2 | fixed machinery DL
            L_1 [IS] 40 * lbf_ft2 | lbf_ft2, kPA, 2 | ASCE7-O5 LL
            b_1 [IS] 10 * inch | inch, mm, 2 | beam width
            h_1 [IS] 18 * inch | inch, mm, 2 | beam depth
            E_1 [IS] 29000 * kip_in2 | kip_in2, MPA, 2 | modulus of elasticity
            Fb_1 [IS] 20000 * lbf_in2 | lbf_in2, MPA, 2 | allowable stress   
            
            This command reads definitions from a file.
            | VALTABLE | data/beam1.csv | Beam Geometry, all, num

            This command reads and inserts an image.
            | IMAGE | image/beam1.png | Beam Diagram, 60, num, --

            The CALC assignment evaluates equations with variables. Formatting
            parameters are similar to definitions. 

            Uniform Distributed Loads _[C]
            dl_1 [CALC] 1.2 * (spc_1 * (D_1 + D_2 + D_3) + D_4) | kip_ft, kN_m, 2 | Dead load [ASCE7-05 2.3.2]

            ll_1 [CALC] 1.6 * spc_1 * L_1 | kip_ft, kN_m, 2 | Live load [ASCE7-05 2.3.2]
            
            omega_1 [CALC] dl_1 + ll_1 | kip_ft, kN_m, 2 | Total load [ASCE7-05 2.3.2]
            
            """)

.. dropdown:: [ 4 ] Add another API method - rv.V() rVals
    
    This section includes the | FUNCTION |  command that imports rval functions
    from a Python file for use with EVAL assignments.
    
    .. code-block:: python

        # %% rv.V("""Beam Response
        rv.V("""Beam Response

            The FUNCTION command imports functions from a Python file and generates a
            summary table.  Once imported they may be invoked in EVAL assignments using
            previously defined values as arguments. In this exammple the functions
            calculate section properties, moments and deflections. The function file,
            (or any file), can be opened with alt+p when the cursor is in the file name.
            
            | FUNCTION | sectprop.py | Beam functions

            The EVAL assignment evaluates a function using previously defined variables.
            Formatting parameters are similar to definitions. 

            modulus_1 [EVAL] rectmod(b_1, h_1) | in3, cm3, 2 | rectangle - S (sectprop.py)

            inertia_1 [EVAL] rectinertia(b_1, h_1) | in4, cm4, 1 | rectangle - I (sectprop.py)
            
            | IMAGE2 | image/ss-beam2.png, image/ss-beam1.png | Moment diagram, Deflection diagram, 46, 54, num, num
            
            σ1 = M1 / S1 _[M]  

            The following equations calculate, evaluate and compare values.

            Maximum bending _[B]
            m_1 [CALC] omega_1 * spn_1**2 / 8 | ftkips, mkN, 2 | Mid-span UDL moment 
            fb_1 [CALC] m_1 / modulus_1 | lbf_in2, MPA, 1 | Bending stress 

            Comparison assignments evaluate to true or false and provide corresponding
            output text. For the comparison operator help file open [ compare ].

            Check stress ratio _[B]    
            fb_1 < Fb_1 | kip_in2, 2, OK, >>> NOT OK | Stress ratio 

            Maximum deflection _[B]
            delta_1 [EVAL] midspan_delta(spn_1, omega_1, E_1, inertia_1) | inch, mm, 2 | mid-span deflection (sectprop.py)

            The following rv.R() API is merged. It runs a script from the rvsrc/script
            folder and dynamically generates a plot that is inserted in a merged rv.I()
            IMAGE command. The processing details of rv.R() are determined by the script
            type. The namespace is specified in the comment headers.

            """)


.. dropdown:: [ 5 ] Add anothere API method - rv.R() Run
    
    This API executes scripts of various types including Python and markdown
    scripts. This API does not generate doc content. The tutorial shows how to
    run a Python script with variables in the rivt file, functions in the script
    and alias file paths.  It is merged with the previous section using header
    settings
    
    .. code-block:: python

        rv.R("""Beam Deflections vs Span | secmerge | python

        # A script that writes a png plot file of Deflection vs. Span
        # namespace newspc
        # mergefile mid-deflect.py
        #
        spans_ft = list(range(10, 25))  # spans, ft
        w_klf = 1.0  # uniform load, kip/ft
        e_ksi = 29000.0  # modulus of elasticity, ksi (steel)
        i_in4 = 301.0  # moment of inertia, in^4
        png_file = r"*_img*\\bm_deflect.png"
        deflection() # write plot 

    """)

.. dropdown:: [ 6 ] Add anothere API method - rv.I() Insert
    
    Insert image generated by previous script.
    
    .. code-block:: python

        rv.I("""Deflection plot | secmerge 

            | IMAGE | img/bm_deflect.png | Deflection vs. Span, 65, num, -- 

            """)


.. dropdown:: [ 7 ] Finally add the Doc API method - rv.D()
    
    The Doc API publishes formatted *docs* and exits rivtlib. The
    primary command is the PUBLISH  command which specifies the doc title
    and type. It imports a setting file stored in rvsrc/scripts. The  ENDNOTES 
    command is also demonstrated. The API includes the PDFATTACH command. 

    .. code-block:: python

        # %% rv.D("""End Notes
        rv.D("""End Notes
            
            The rv.D() Doc API is included at the end of a rivt file. Thie text in this
            API does not add content to the rivt doc, but the API can be copied to the
            public file using standard heading parameters.

            The ENDNOTES command assigns a section number and writes the endnotes at the
            end of rivt doc, with the option of putting them on a new page. The file is
            stored in the data folder.

            | ENDNOTES | endnotes1.txt | --
            
            The PUBLISH command has three parameters. The first specifies the doc title,
            the second the publication settings file and the third the publication type
            as either txt, pdf or html. Publication settings are stored in a .ini folder
            in rvsrc/script. Published files are written to sub-folders of the
            _published folder. 

            | PUBLISH | Example 1 - Typical rivt doc | docsettings.ini | pdf

            A README.md version of the doc or report is always written to the
            rivt-project and _rvpublic folders. The README is automatically displayed
            and searchable across Github. 

            """)


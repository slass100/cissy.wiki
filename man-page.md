## Man Page

    CISSY(1)                         User Commands                        CISSY(1)

    NAME
       cissy - csv delimited text processing utility/tool

    SYNOPSIS
       cissy [OPTIONS]

    DESCRIPTION
       Cissy  is  a  stream (file or pipeline) processor used to perform basic
       transformations on delimited text files.  It's primary goal is to  eas‐
       ily  process  delimited files for reformating and sorting (see EXAMPLES
       below).

       Command-line args are processed first to last, so later args can  over‐
       ride initial args.


       Input/Output


          -i <input filename>

              reads from stdin, unless input file is specified

          -o <output filename>

              reads from stdout, unless output file is specified


       Processing Options
         -d <in/out delimiter>

              Field separator

         -di <input delimiter>

              Field separator

         -do <output delimiter>

              Field separator



         -q <in/out quote character>

              Quoted text character

         -qi <input quote character>

              Input quoted text character

         -qo <output quote character>

              Output quoted text character



         -c <list of columns>

              comma separated list.  See EXAMPLES


    EXAMPLES
       Selective Output


          cissy -c 3

              output only the 3rd column


          cissy -c 3,1,2,4-

              move the 3rd column to the front


      Sorting


          cissy -c 2,1- | sort | cissy -c 2-

              sort by the 2nd column using sort(1).



    BUGS
       Report bugs to the Github bugtracker.


    AUTHOR
       Written by Steven Lass.

    COPYRIGHT
       Apache 2.0 License

    SEE ALSO
       awk(1), sed(1), sort(1), tr(1)


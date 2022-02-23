# Rationale for this project

The Swedish alcohol monopoly provide writers with lists of new products that will be released.
The lists are excel documents with a somewhat standard format, i.e. it's usually the same format.
Writers then need to transfer this information to text. 

The pilsner-excelconverter will read one excel file and convert each sheet to a section with blog-friendly text for each row in the excel.

Headers are handled by matching for values on a row that we know are used in the excel sheet, such as "Varunr", "Rubrik" and "Produktnamn", and when a row matches headers are populated from that row. Some fuzziness is allowed, so that a header "Volym (ml)" will match the defined header "Volym", and some headers that we know can vary, such as "Produktnamn" and "Namn" are both treated as "Produktnamn" in the output.

Header field info [here](https://github.com/flygarej/pilsner-excelconverter/wiki/Header-fields)






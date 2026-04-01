a command is made of a keyword and arguments separated by spaces , empty arguments are submitted with ‘-‘ or ‘x’ 
( this should be easy as they are on the same key)
some commands may also require additional arguments 
  additional parameters specifying scope may also be supplied
  additional parameters acting as filters and their corresponding logical operators may also be added
  multiple parameters may be submitted by separating them with the comma (,)
extra argument parameter pairs can be specified using quotation marks (“”)
for example : 
select add “filter,apple,exclude” -  
this is an example where we are adding all things NOT called apple to our selection

to put it simply : 
keyword + arg + arg2 + scope
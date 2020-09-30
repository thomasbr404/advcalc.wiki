# What is advcalc?

* * *

advcalc is a project of mine to add a challenge to my highschool math classes and also over time make the classes easier by making an efficient calculator program.

It's basically a miniature programming language built on PLY (Python Lex-Yacc) that only works with mathematical operators. This is meant to make the code more efficient and make the software easier to use.

# What can it do right now?

* * *

### advcalc can currenty:

- Tokenize integers   
- Tokenize operators (+, -, *, /)   
- Tokenize FLOAT, NAME, and EQUALS   
- Return the tokenized integers and operators in a tree format (tuple)
- Actually carry out the functions of the operators (execution)</div>

# What is planned for the near future?

* * *

- Allow the usage of variables

# How does it work?

* * *

Using the python library PLY, the code takes in integers, operators, decimals, and variables. Currently, it just spits the integer back out at you, and if it's anything other than an integer it just says what it is and why it isn't an integer. I do not envy developers who write actual fully fledged languages. This is hard enough for me to make compact and well written, so I'm absolutely blown away by the complexity of other languages.

These docs will get extended as this project gets more advanced. Right now, it's really simple.

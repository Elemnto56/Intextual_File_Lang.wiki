RawText, is short for "Rawness of Intext", or "Raw is a Really Awful Way to Write in Intext". What it stands for is up to what you want it to be. RawText will in the future will have multiple things implemented into it, and each with a version number, will be tracked. 

### RawAST
**🛈 v0.6.1-pre and above only**

RawAST is a directive of RawText. RawAST allows you to program an Abstract Syntax Tree (AST). For comparison, standard ISEC takes Intext code, then makes tokens -> parses the tokens into an AST -> the interpreter shows output. Even though this process short, it takes longer than just simply making an AST, and interpreting it. I'd recommend those who like code that runs fast, and/or likes working low-level to use RawAST.

**How to change standard Intext to RawAST**
At the very first line, add the directive: 
``` plaintext
@RawAST
```

***

## RawAST Syntax
Be warned: RawAST is very verbose and strict. Expect to type a lot. Here are some things to know about ASTs:
### Components of an AST
Here is an example AST for Intext:
``` JSON
[
  {
    "type": "declare",
    "var_type": "int",
    "var_name": "x",
    "var_value": "5"
  },
  {
    "semicolon": ";"
  },
  {
    "type": "output",
    "value": "x"
  },
  {
    "semicolon": ";"
  }
]
```
This can be fed right into the interpreter to see your output. Though, what do certain things mean? Well, for starters, let's discuss why it looks like that. It's in a structured manner, because ASTs are put in JSON files. Due to this, they have to follow JSON rules as well. The interpreter reads the JSON, and outputs.

As for the parts of it, notice how each are separated neatly by curly braces ({}) and commas? Those are called nodes. The top one is a declare node, and the very bottom is a semicolon node. Both will be explained more deeply later in this chapter. 

In each node are keys, or sub-nodes. Some nodes contain, what are called, Super Keys, which are given the special name, due to their multi-purpose usage across nodes. The most notable Super Key being, ``type``. Each node depending on a Super Key requires a certain amount of keys. Each amount will be specified in the chapter.

As for the semicolon nodes, those are called Special Nodes. Special Nodes don't have many keys, and usually follow other nodes. Semicolon nodes must follow the end of each standard node such as declare or output. Don't worry, the only key is ``semicolon``, and the only value is ``;`` which can only be assigned to the key ``semicolon``.

### Declare Syntax of AST
Here is an example node of declare:
``` JSON
[
 {
  "type": "declare",
  "var_type": "int",
  "var_name": "x",
  "var_value": "5"
 }
]
```
***Notice how strict it is? Let's break it down***

In the case of declare, three keys (besides the ``type`` Super Key) are required. Those being:
``var_type`` , 
``var_name`` , 
and ``var_value``.

#### What the keys mean and how to use them 
- ``var_type`` requires a value type such as ``int``, ``bool``, ``float``, ``string``, or ``char``. This specified, so the interpreter knows how to assign ``var_value``.
- ``var_name`` is the name of the variable. The name can be anything, just make sure to use underscores, and not dashes. 
- ``var_value`` is the value of the variable. It can be an integer, boolean, or string. It just depends on the ``var_type``. For example, if ``var_type`` is ``int``, then ``var_value`` should be:
``` JSON
"var_value": "5"
```
***

## Output Syntax of AST
Here is an example of output:
``` JSON
[
 {
  "type": "output",
  "value": "Hello World"
 }
]
```

***Let's break this down***

This syntax is much less bloated than declare. Though, there still some rules. In output, the only required key is ``value``. ``value`` can either represent a literal, or variable. Just make sure if it's referring to a variable, that it's using the value from the key of ``var_name`` from the declare node.

Notice how in the "Components of an AST" section includes an example of outputting a variable, and how the output refers to the var_name? That is what is considered valid. As for literals, regardless of what type it is, make sure it is the value of the ``value`` key, and is in double-quotes.

## Common Errors & Things not fully addressed
I'll try to keep this section sort, as ISEC should point out the errors well enough for you to know what went wrong. 

- **Error: No double-quotes**

This is a non-negotiable. Double-quotes are required for JSON, and must be used for the value of any key, even if Super Key. Failing to do so, could cause code to not become outputted correctly.

#### **Requirement: Each node must be seperated with a comma**

Each node must end their right-sided curly brace with a comma, like ``},`` unless it's the last node. Failing to do so, goes against JSON's rules, and will mess up output
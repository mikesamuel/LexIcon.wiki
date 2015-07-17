## Background

Many security problems because nodes in a distribute system misinterpret strings received from an attacker, E.g. buffer overflows.

Others arise because a message from trusted source node includes content controlled by an attacker, and the deserializer makes
different assumptions about the grammar from the source.  E.g. XSS, and SQL injection.

We harden parsers to make fewer assumptions until credentials have been unpacked and the message authorized to deal with
the first problem.

We use tools like templates, sanitizers, and escapers to compose trustworthy strings so that

1. the message falls in a subset of the language that is unlikely to exercise syntactic corner-cases in non-conforming parsers,
2. the message parses to an AST whose high-level structure is independent of any attacker controlled strings,  
3. bytes specified by an attacker can only specify low-privilege instructions


## Problem

There are many *message languages* used to author network messages (HTML, JavaScript, CSS, SQL, etc.) and the number is increasing.

There are many languages used to author network applications (C++, Java, PHP, JavaScript, Go, Rust) and the number is increasing.

There is a limited supply of experienced engineers to write hardened parsers and tools for (n<sub>M</sub> * n<sub>A</sub>) message language, application language pairs.

Many *security vulnerabilities* result because high-quality hardened tools are not available.
Other applications suck because authors choose not to implement features that could be implemented were such tools available.


## Goal

Allow n<sub>M</sub> message language grammar maintainers plus n<sub>A</sub> application language backend maintainers to provide hardened high-quality tools with a consistent interface so that the internet is more secure and sucks less.

This project will be a success if best practices for application authors is to use [contextually escaped template language](https://developers.google.com/closure/templates/docs/security#autoescaping) provided by this language and maintained by a small group of people tracking the HTML5, EcmaScript, and similar standards.


## System High Level Design

Specialists in message languages maintain tools specified in lexIcon.  They can use

1. A system of macros that desugar analytic EBNF grammar to programs in LexIcon.
2. Hand-written LexIcon code.

to produce

1. *Encoders* that map acyclic data values (think the value domain of JSON) to strings.
2. *Decoders* that map strings to acyclic data values.
3. *Sanitizers* that map strings into the language to strings in a reliable subset of the same language stripping high-privilege instructions.
4. A pausable partial parser that can be applied to strings from a template language to choose the appropriate stack of encoders/decoders/sanitizers to safely compose a message string from trusted template content and untrusted data values.

There are a number of application language backends that take a LexIcon code and produce application language code.  For example, the Java backend takes a LexIcon program, and produces a Java package with public classes for each tool.



### Annotated Grammars

The grammar macros include *annotations* that specify that some options are in the input grammar, and some are in the *safe* subset of the language.  If the sanitizer is specified entirely via the grammar macros, it is possible to extract and publish two different grammars -- the full input grammar and the grammar for the safe subset.

The grammar macro also includes *data value annotations* that relate characters in the input to parts of an acyclic data value.  A matched encoder/decoder pair can be extracted from the same grammar such that `decoder(encoder(x)) == x`.

### Output Conventions

Every tool is modeled as a mapping from a left-to-right read of a tape to a left-to-right write to an output.

If the tool is a decoder, then the output is a series of instructions like (start-list, start-string, ... end-string, end-list)
that specify how to build the value.

If the tool is an encoder or sanitizer, then the output is a series of code-units in the output language.

## LexIcon language design

A tool-box (a compilation unit comprising related encoders, decoders, sanitizers, context fn) for an application language is specified as a set of productions written in an EBNF-like system of macros and functions hand-written in LexIcon.

Like [Icon](https://www.cs.arizona.edu/icon/) and [Converge](http://convergepl.org/), LexIcon programs have a 3-tiered design:

1. Functions take inputs and may succeed in producing an output, or fail to produce any output.
2. Statements comprise function bodies, may succeed or fail, may have side effects, and may evaluate expressions.
3. Expressions have no side effects but produce a value.

Converting the analytic grammar `(A / B)` to a LexIcon program involves trying the statement `A`.  If `A` passes, then use its result, otherwise roll-back any side-effects that resulted from `A` and execute `B`.

### LexIcon Pre-Compiler Passes

Between the language parser and the backend are several passes that preserve overall system properties.

1. A *LR checker* that identifies left-recursive operations on cursors and which rewrites programs to use
   A. Warth's [grow-the-seed](http://www.vpri.org/pdf/tr2007002_packrat.pdf) approach to handling LR in packrat parsers by rewriting left-recursive calls as a seed followed by a loop that can use meta-markers on the output to get a right-to-left post-processing pass to push-back output to before the start of the seed.  (This may have to be implemented on grammars pre-macro expansion).
2. A *fixed point* is computed for each re-entrant function so that we can ensure termination.
    In almost all cases, this means that a recursive call reports failure to its caller if it doesn't advance an input cursor.
3. A *snapshot and recover* pass which inserts snapshot instructions

        let end_of_buffer = end_of(buffer)

    and recover instructions

        truncate(buffer, end_of_buffer)

    around blocks that can modify an input and fail to reset state on failure.
    This allows the programmer to code for the happy case, while maintaining invariants.


### Data-types

The set of data-types is constrained by the need to allow snapshot&recover as specified above.
Specifically, we allow

1. immutable acyclic data values (again, the value domain of JSON)
  * strings (of a particular code-unit type)
  * lists
  * key/value relations,
  * integral & floating numbers (widths are backend specific)
  * booleans
  * a special null value
2. cursors that point into complex data values like strings, lists, key/value relations
3. shallow pointers to immutable data values
4. output buffers that are typed with the kind of code-unit
5. cursor snapshots which can be used to truncate buffers or reset cursors
6. restricted domain `enum` types and sets of the same
7. a single code-unit of known type
8. grow-only stacks with immutable element type

We might be able to provide other collection types like B-tree based immutable sets and maps.

### User Overrides

Many sanitizers allow user-defined policies.  Some amount of policy can be implemented by threading inputs through the program and checking them, but not all policies can be thus implemented.  Known use cases include

1. Complex policy logic : for example, URL rewriting to pass through a proxy while load balancing.
2. [Trademark](https://en.wikipedia.org/wiki/Trademark_(computer_security)) checking logic : for example, privileging the output of a trusted sanitizer.
3. Delaying signing until the substring has been sanitized by the tool instead of using a signature based on the unsanitized input.

Call-outs to user-supplied code allow a high-level of customization while providing an easier migration path from existing substandard tools. 

Productions in the grammar or functions in the language can be specified as overridable meaning they have
a default implementation, but a backend must allow clients to specify an alternate implementation which may append any well-structured value to any appendable input, advance any cursor input, or mutate any pointer, and may either pass or succeed.

Static analysis passes must make worst-case assumptions about user overrides.

Grammar authors can wrap overrides to double check that overrides don't naively produce output that falls outside a safe output grammar.


### Aliasing

Snapshot & recover in the presence of aliasing is possible only when recover is idempotent.
Aliasing is also a common source of bugs.

We prohibit all aliasing of mutable values.  The statement

   let x = y

is not allowed if y is still live at the end of statement execution, even if it is live because of inserted recover instructions.

Functions may only pass any given mutable value as one parameter.

Function calls are statement level operations, not expressions.  Any values received from a function are extracted from pointers passed in.

Backends that need to `free` or `delete` immutable values allocated on the heap have
to correctly free immutable values assigned to pointers from within overridden functions.


### Optimizations

#### (A && B) when B -> A

The grammar macro for expanding the string `"foo"` might expand to something like

    require not empty(inp + 1) && read(inp) == 'f';
    require not empty(inp + 2) && read(inp + 1) == 'o';
    require not empty(inp + 3) && read(inp + 2) == 'o';

At the statement level,

    require X; require Y

is equivalent to

    require X && Y

and then we can move existential checks (`empty`) left to get

    require not empty(inp + 1) && not empty(inp + 2) && not empty(inp + 3)
        && read(inp) == 'f' && read(inp + 1) == 'o' && read(inp + 2) == 'o';

to where we can gather like terms and check for implication to arrive at

    require not empty(inp + 3)
        && read(inp) == 'f' && read(inp + 1) == 'o' && read(inp + 2) == 'o';

where a backend could easily recognize a substring match and delegate to a
builtin library function.

### Alternations to table lookups

TODO

## Language backends

We provide a generic backend that produces a parse-tree in a Java-like language that includes pointers and free/delete instructions.  The Java backend converts the free/delete instructions to no-ops and convert an `int*` to `int[]` of length 1.

Many other backends can be built by translating the generic parse-tree to their parse-tree format, and then serializing the output.

### Readable output code.

Black-hats who notice something off in security-critical software will investigate a bug for the expected reward and are familiar with exploit generation tools; but end-users will stop investigating earlier if they can't step through it in their favorite IDE's debugger and are less likely to go to the LexIcon source.

Producing code for `(A / B)` like

    a_pass: {
      a_fail: {
        // Generated code that does break a_fail on failure.
        break a_pass;
      }
      b_pass: {
        b_fail: {
          // Generated code that does break b_fail on failure.
          break b_pass;
        }
        break overall_fail;
      }
    }
    break overall_pass;

is correct, but so different from the way code is normally structured
that many will just give up.

A generic post-processing pass converts this kind of structure to
use more conventional structures where possible by trying to minimize
the number of labelled blocks.

Since the java-like language generator never generates exception handling
structures, we can assume all non-local transfers of control pass through
generated code, not into it.

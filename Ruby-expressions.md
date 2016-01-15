# Alias - method

    alias new_method old_method
    alias :new_method :old_method

    Returns: nil

`alias` creates an alias `new_method` of method `old_method` in the class base context. Any valid method names are permitted. Both methods may be expressed as a raw method name or as any form of symbol literal.

# Alias - global variable

    alias $new_gvar $old_gvar

    Returns: nil

`alias` creates an alias `$new_gvar` of global variable `$old_gvar`. Any valid global variable names are permitted, except you may not create aliases of numbered backreferences e.g. `$1`.

# Undef - method

    undef method_name, :method_name2, ...

    Returns: nil

`undef` marks 1 or more methods as undefined in the class base context. Any valid method names are permitted.  Methods may be expressed as raw method names or as any form of symbol literals.

# If/unless

    if <cond> then <stmts> [ elsif <cond> then <stmts> ... ] [ else <stmts> ] end
    if <cond>; <stmts> [ elsif <cond>; <stmts> ... ] [ else <stmts> ] end
    if <cond>
      <stmts>
    [ elsif <cond>
      <stmts> ... ]
    [ else <stmts> ]
    end

    unless <cond> then <stmts> [ else <stmts> ] end

    <stmt> if <cond>
    <stmt> unless <cond>

    Returns: The value of the statements block that was executed by the expression, or if none was, `nil`

Standard if-then-else statement. The `then` keyword is optional if it is preceded by a semicolon or a newline. `unless` is the reverse of `if` - it succeeds if the condition is falsy.

If/unless statement modifiers cause their statement to be executed only if their test succeeds.

## Condition expressions

The condition expression in if/unless expressions, and in some other expressions, is processed with some special rules.
- If the condition is composed of any of the following structures, it will apply these rules to each subcomponent of them:
 - Logical operations i.e. `and`, `or`, `&&` and `||`
 - Grouped expressions or begin/end expressions i.e. `(...)` or `begin ... end`
- If the condition is a multiple left-hand-side assignment e.g. `a, b = true, false`, this is a compile time error - there is no technical reason this must be the case but apparently Ruby creators find the idea of a multiple assignment in a conditional expression to be so particularly unintuitive and confusing that they've disallowed it
- If the condition is an assignment of a literal, Ruby may warn you that perhaps you meant `==`, not `=`
- If the condition is a regular expression literal, this is treated as syntax shorthand for a match to `$_` i.e. `/hello/` is treated as `/hello/ =~ $_` except that no named capture assignment is performed
- If the condition is some other type of literal, it may issue a warning
- If the condition is a range literal, it is treated as a flip-flop

# While/until

  304        | k_while $@11 expr_value do $@12 compstmt k_end
   25     | stmt modifier_while expr_value
  307        | k_until $@13 expr_value do $@14 compstmt k_end
   26     | stmt modifier_until expr_value

  308        | k_case expr_value opt_terms case_body k_end
  309        | k_case opt_terms case_body k_end
  312        | k_for for_var keyword_in $@15 expr_value do $@16 compstmt k_end
  314        | k_class cpath superclass @17 bodystmt k_end
  317        | k_class tLSHFT expr @18 term @19 bodystmt k_end
  319        | k_module cpath @20 bodystmt k_end
  321        | k_def fname @21 f_arglist bodystmt k_end
  324        | k_def singleton dot_or_colon $@22 fname $@23 f_arglist bodystmt k_end

# Rescue

   27     | stmt modifier_rescue stmt
  419 opt_rescue: keyword_rescue exc_list exc_var then compstmt opt_rescue

# Ensure

  426 opt_ensure: keyword_ensure compstmt

# BEGIN{}

   10 top_stmt: keyword_BEGIN $@2 '{' top_compstmt '}'

# END{}

   28     | keyword_END '{' compstmt '}'

# Begin/end

  280        | k_begin @8 bodystmt k_end


# Super

   64        | keyword_super command_args
  409            | keyword_super paren_args
  410            | keyword_super

# Yield

   65        | keyword_yield command_args
  289        | keyword_yield '(' call_args rparen
  290        | keyword_yield '(' rparen
  291        | keyword_yield

# Return

   66        | keyword_return call_args
  288        | keyword_return

# Break

   67        | keyword_break call_args
  325        | keyword_break

# Next

   68        | keyword_next call_args
  326        | keyword_next

# Redo

  327        | keyword_redo

# Retry

  328        | keyword_retry

# Comments
\#
=begin/=end

# Magic comments

# Special variables
__ENCODING__
__FILE__
__LINE__
self

# Embedded data

__END__

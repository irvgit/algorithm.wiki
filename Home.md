# algorithm
Welcome to the algorithm wiki!

# About
algorithm is an algorithm library extending and uniforming the standard library's algorithm collection, providing consistency and completeness.

This library implements (or at least soon will) all core algorithms missing from the standard library.

This library is:

- Single header only
- No external dependency
- Lightweight
- ADL/namespace polution free
- Entirely constexpr
- Fully type restraint following the standard.
- Consistently written, formatted, and conventionalized.

# Motivation
 
In C++ (as of C++23), there is copy_if, but no move_if.

There is find/find_last, find_first_of but no find_last_of, nor replace_first/last_of

This is just a few examples, the list goes on...

# Contents:
The list of algorithms currently implemented in this library are as follows:
- copy_while
- copy_if_while
- copy_first_while
- copy_first
- copy_first_if_while
- copy_first_if
- copy_last_while
- copy_last
- copy_last_if_while
- copy_last_if
- copy_nth_while
- copy_nth
- copy_nth_if_while
- copy_nth_if
- copy_first_nth_while
- copy_first_nth
- copy_first_nth_if_while
- copy_first_nth_if
- copy_last_nth_while
- copy_last_nth
- copy_last_nth_if_while
- copy_last_nth_if

- move_while
- move_if_while
- move_if
- move_first_while
- move_first
- move_first_if_while
- move_first_if
- move_last_while
- move_last
- move_last_if_while
- move_last_if
- move_nth_while
- move_nth
- move_nth_if_while
- move_nth_if
- move_first_nth_while
- move_first_nth
- move_first_nth_if_while
- move_first_nth_if
- move_last_nth_while
- move_last_nth
- move_last_nth_if_while
- move_last_nth_if

- move_if_noexcept_while
- move_if_noexcept_if_while
- move_if_noexcept_if
- move_if_noexcept_first_while
- move_if_noexcept_first
- move_if_noexcept_first_if_while
- move_if_noexcept_first_if
- move_if_noexcept_last_while
- move_if_noexcept_last
- move_if_noexcept_last_if_while
- move_if_noexcept_last_if
- move_if_noexcept_nth_while
- move_if_noexcept_nth
- move_if_noexcept_nth_if_while
- move_if_noexcept_nth_if
- move_if_noexcept_first_nth_while
- move_if_noexcept_first_nth
- move_if_noexcept_first_nth_if_while
- move_if_noexcept_first_nth_if
- move_if_noexcept_last_nth_while
- move_if_noexcept_last_nth
- move_if_noexcept_last_nth_if_while
- move_if_noexcept_last_nth_if

- replace_while
- replace_if_while
- replace_first_while
- replace_first
- replace_last_while
- replace_last
- replace_first_if_while
- replace_first_if
- replace_last_if_while
- replace_last_if
- replace_nth_while
- replace_nth
- replace_nth_if_while
- replace_nth_if
- replace_first_nth_while
- replace_first_nth
- replace_last_nth_while
- replace_last_nth
- replace_first_nth_if_while
- replace_first_nth_if
- replace_last_nth_if_while
- replace_last_nth_if

- replace_any_of_while
- replace_any_of
- replace_first_of_while
- replace_first_of
- replace_last_of_while
- replace_last_of
- replace_nth_of_while
- replace_nth_of
- replace_first_nth_of_while
- replace_first_nth_of
- replace_last_nth_of_while
- replace_last_nth_of

# Longest-Valid-Parenthesesongest Valid Parentheses

This repository contains a C++ solution to the Longest Valid Parentheses problem.

The program finds the length of the longest substring containing well-formed parentheses using Dynamic Programming.

Approach

Use a DP array to store the length of the longest valid parentheses substring ending at each index.

Check consecutive () pairs.

Handle nested and consecutive valid parentheses.

Update the maximum length at each step.

Complexity Analysis

Time Complexity: O(n)

Space Complexity: O(n)

Example

Input: s = ")()())"

Output: 4

Language

C++

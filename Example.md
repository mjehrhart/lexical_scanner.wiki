Passed in the text below (via file path -> ```lexical_scanner::lexer(file_path)```
```rust
use std::ops::Deref;
 
#[allow(
    dead_code,
    clippy::upper_case_acronyms,
    clippy::enum_variant_names,
    non_camel_case_types
)]

impl Deref for Token {
    type Target = Token;

    fn deref(&self) -> &Self::Target {
        &self
    }
}
```

Results

0. KW_Use
1. WhiteSpace
2. Word("std")
3. PathSep
4. Word("ops")
5. PathSep
6. Word("Deref")
7. Semi
8. Newline
9. Newline
10. Pound
11. BracketLeft
12. Word("allow")
13. ParenLeft
14. Newline
15. WhiteSpace
16. WhiteSpace
17. WhiteSpace
18. WhiteSpace
19. Word("dead_code")
20. Comma
21. Newline
22. WhiteSpace
23. WhiteSpace
24. WhiteSpace
25. WhiteSpace
26. Word("clippy")
27. PathSep
28. Word("upper_case_acronyms")
29. Comma
30. Newline
31. WhiteSpace
32. WhiteSpace
33. WhiteSpace
34. WhiteSpace
35. Word("clippy")
36. PathSep
37. Word("enum_variant_names")
38. Comma
39. Newline
40. WhiteSpace
41. WhiteSpace
42. WhiteSpace
43. WhiteSpace
44. Word("non_camel_case_types")
45. Newline
46. ParenRight
47. BracketRight
48. Newline
49. Newline
50. KW_Impl
51. WhiteSpace
52. Word("Deref")
53. WhiteSpace
54. KW_For
55. WhiteSpace
56. Word("Token")
57. WhiteSpace
58. CurlyBraceLeft
59. Newline
60. WhiteSpace
61. WhiteSpace
62. WhiteSpace
63. WhiteSpace
64. KW_Type
65. WhiteSpace
66. Word("Target")
67. WhiteSpace
68. Eq
69. WhiteSpace
70. Word("Token")
71. Semi
72. Newline
73. Newline
74. WhiteSpace
75. WhiteSpace
76. WhiteSpace
77. WhiteSpace
78. KW_Fn
79. WhiteSpace
80. Word("deref")
81. ParenLeft
82. And
83. KW_Self
84. ParenRight
85. WhiteSpace
86. RArrow
87. WhiteSpace
88. And
89. KW_SELF
90. PathSep
91. Word("Target")
92. WhiteSpace
93. CurlyBraceLeft
94. Newline
95. WhiteSpace
96. WhiteSpace
97. WhiteSpace
98. WhiteSpace
99. WhiteSpace
100. WhiteSpace
101. WhiteSpace
102. WhiteSpace
103. And
104. KW_Self
105. Newline
106. WhiteSpace
107. WhiteSpace
108. WhiteSpace
109. WhiteSpace
110. CurlyBraceRight
111. Newline
112. CurlyBraceRight
113. Newline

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
10. Stopped("///")
11. Word("Token")
12. WhiteSpace
13. Word("field")
14. WhiteSpace
15. Word("and")
16. WhiteSpace
17. Word("description")
18. WhiteSpace
19. KW_For
20. WhiteSpace
21. Word("lexical")
22. WhiteSpace
23. Word("scanner")
24. Newline
25. Pound
26. BracketLeft
27. Word("allow")
28. ParenLeft
29. Newline
30. WhiteSpace
31. WhiteSpace
32. WhiteSpace
33. WhiteSpace
34. Word("dead_code")
35. Comma
36. Newline
37. WhiteSpace
38. WhiteSpace
39. WhiteSpace
40. WhiteSpace
41. Word("clippy")
42. PathSep
43. Word("upper_case_acronyms")
44. Comma
45. Newline
46. WhiteSpace
47. WhiteSpace
48. WhiteSpace
49. WhiteSpace
50. Word("clippy")
51. PathSep
52. Word("enum_variant_names")
53. Comma
54. Newline
55. WhiteSpace
56. WhiteSpace
57. WhiteSpace
58. WhiteSpace
59. Word("non_camel_case_types")
60. Newline
61. ParenRight
62. BracketRight
63. Newline
64. Newline
65. KW_Impl
66. WhiteSpace
67. Word("Deref")
68. WhiteSpace
69. KW_For
70. WhiteSpace
71. Word("Token")
72. WhiteSpace
73. CurlyBraceLeft
74. Newline
75. WhiteSpace
76. WhiteSpace
77. WhiteSpace
78. WhiteSpace
79. KW_Type
80. WhiteSpace
81. Word("Target")
82. WhiteSpace
83. Eq
84. WhiteSpace
85. Word("Token")
86. Semi
87. Newline
88. Newline
89. WhiteSpace
90. WhiteSpace
91. WhiteSpace
92. WhiteSpace
93. KW_Fn
94. WhiteSpace
95. Word("deref")
96. ParenLeft
97. And
98. KW_Self
99. ParenRight
100. WhiteSpace
101. RArrow
102. WhiteSpace
103. And
104. KW_SELF
105. PathSep
106. Word("Target")
107. WhiteSpace
108. CurlyBraceLeft
109. Newline
110. WhiteSpace
111. WhiteSpace
112. WhiteSpace
113. WhiteSpace
114. WhiteSpace
115. WhiteSpace
116. WhiteSpace
117. WhiteSpace
118. And
119. KW_Self
120. Newline
121. WhiteSpace
122. WhiteSpace
123. WhiteSpace
124. WhiteSpace
125. CurlyBraceRight
126. Newline
127. CurlyBraceRight
128. Newline
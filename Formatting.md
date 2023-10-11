### Patch format
1. Rebase interactive to commit C0
```bash
git rbi C0~
```
2. Update `.clang-format`
```bash
cat <<EOF > storage/innobase/.clang-format
AlwaysBreakAfterDefinitionReturnType: TopLevel
AlwaysBreakAfterReturnType: TopLevel
AlignConsecutiveAssignments: true
AlignConsecutiveDeclarations: true
SpaceBeforeAssignmentOperators: true
UseTab: Always
TabWidth: 8
IndentWidth: 8
ContinuationIndentWidth: 8
BreakBeforeBinaryOperators: All
PointerAlignment: Left
BreakBeforeBraces: Custom
ColumnLimit: 79
BraceWrapping:
  AfterFunction: true
AccessModifierOffset: -8
EOF
```
3. Make patch
```bash
git show -U0 --no-color HEAD storage/innobase|clang-format-diff -p1> ~/tmp/format.diff
```
4. Edit patch, delete extra hunks, save optionally to unique name
```bash
emacs ~/tmp/format.diff
```
5. Apply patch
```bash
patch -p0 < ~/tmp/format.diff
```
6. Continue rebase, fix conflicts
```bash
git rebase --cont
```
### Interactive formatter
https://zed0.co.uk/clang-format-configurator/

### Common config
```
---
Language:        Cpp
AccessModifierOffset: -2
AlignAfterOpenBracket: Align
AlignConsecutiveAssignments: false
AlignConsecutiveDeclarations: false
AlignEscapedNewlines: Right
AlignOperands:   true
AlignTrailingComments: true
AllowAllArgumentsOnNextLine: true
AllowAllConstructorInitializersOnNextLine: true
AllowAllParametersOfDeclarationOnNextLine: true
AllowShortBlocksOnASingleLine: false
AllowShortCaseLabelsOnASingleLine: false
AllowShortFunctionsOnASingleLine: All
AllowShortLambdasOnASingleLine: All
AllowShortIfStatementsOnASingleLine: Never
AllowShortLoopsOnASingleLine: false
AlwaysBreakAfterDefinitionReturnType: None
AlwaysBreakAfterReturnType: None
AlwaysBreakBeforeMultilineStrings: false
AlwaysBreakTemplateDeclarations: MultiLine
BinPackArguments: true
BinPackParameters: true
BraceWrapping:
  AfterCaseLabel:  true
  AfterClass:      true
  AfterControlStatement: true
  AfterEnum:       true
  AfterFunction:   true
  AfterNamespace:  true
  AfterStruct:     true
  AfterUnion:      true
  AfterExternBlock: true
  BeforeCatch:     true
  BeforeElse:      true
  IndentBraces:    false
  SplitEmptyFunction: true
  SplitEmptyRecord: true
  SplitEmptyNamespace: true
BreakBeforeBinaryOperators: None
BreakBeforeBraces: Custom
BreakBeforeInheritanceComma: false
BreakInheritanceList: BeforeColon
BreakBeforeTernaryOperators: true
BreakConstructorInitializersBeforeComma: false
BreakConstructorInitializers: BeforeColon
BreakStringLiterals: true
ColumnLimit:     79
CommentPragmas:  '^ IWYU pragma:'
CompactNamespaces: false
ConstructorInitializerAllOnOneLineOrOnePerLine: false
ConstructorInitializerIndentWidth: 4
ContinuationIndentWidth: 4
Cpp11BracedListStyle: true
DerivePointerAlignment: false
DisableFormat:   false
ExperimentalAutoDetectBinPacking: false
FixNamespaceComments: true
ForEachMacros:
  - foreach
  - Q_FOREACH
  - BOOST_FOREACH
IncludeBlocks:   Preserve
IncludeCategories:
  - Regex:           '^"(llvm|llvm-c|clang|clang-c)/'
    Priority:        2
  - Regex:           '^(<|"(gtest|gmock|isl|json)/)'
    Priority:        3
  - Regex:           '.*'
    Priority:        1
IncludeIsMainRegex: '(Test)?$'
IndentCaseLabels: false
IndentPPDirectives: None
IndentWidth:     2
IndentWrappedFunctionNames: false
KeepEmptyLinesAtTheStartOfBlocks: true
Language: Cpp
MacroBlockBegin: ''
MacroBlockEnd:   ''
MaxEmptyLinesToKeep: 1
NamespaceIndentation: None
PenaltyBreakAssignment: 2
PenaltyBreakBeforeFirstCallParameter: 19
PenaltyBreakComment: 300
PenaltyBreakFirstLessLess: 120
PenaltyBreakString: 1000
PenaltyBreakTemplateDeclaration: 10
PenaltyExcessCharacter: 1000000
PenaltyReturnTypeOnItsOwnLine: 60
PointerAlignment: Right
ReflowComments:  true
SortIncludes:    true
SortUsingDeclarations: true
SpaceAfterCStyleCast: true
SpaceAfterLogicalNot: false
SpaceAfterTemplateKeyword: true
SpaceBeforeAssignmentOperators: false
SpaceBeforeCpp11BracedList: false
SpaceBeforeCtorInitializerColon: true
SpaceBeforeInheritanceColon: true
SpaceBeforeParens: ControlStatements
SpaceBeforeRangeBasedForLoopColon: true
SpaceInEmptyParentheses: false
SpacesBeforeTrailingComments: 1
SpacesInAngles:  false
SpacesInContainerLiterals: true
SpacesInCStyleCastParentheses: false
SpacesInParentheses: false
SpacesInSquareBrackets: false
Standard:        Cpp11
StatementMacros:
  - Q_UNUSED
  - QT_REQUIRE_VERSION
TabWidth:        8
UseTab:          Never
...
```
### InnoDB
```
cat << EOF > storage/innobase/.clang-format
AlwaysBreakAfterDefinitionReturnType: TopLevel
AlwaysBreakAfterReturnType: TopLevel
AlignConsecutiveAssignments: true
AlignConsecutiveDeclarations: true
SpaceBeforeAssignmentOperators: true
UseTab: Always
TabWidth: 8
IndentWidth: 8
ContinuationIndentWidth: 8
BreakBeforeBinaryOperators: All
PointerAlignment: Left
BreakBeforeBraces: Custom
BraceWrapping:
  AfterFunction: true
AccessModifierOffset: -8
EOF
```
### Emacs for InnoDB
```
(global-font-lock-mode 1)
(setq font-lock-maximum-decoration t)
(turn-on-font-lock)
(show-paren-mode t)
​
(require 'cc-mode)
​
;; Enable javadoc highlighting in C and C++ modes
(let ((javadoc-highlighting
       (list
	'("@\\(author\\|file\\|exception\\|return\\|see\\|version\\)\\>"
	  (1 font-lock-reference-face prepend))
	'("@\\(param\\)\\>[ \t]*\\(\\sw+\\)?"
	  (1 font-lock-reference-face prepend)
	  (2 font-lock-variable-name-face prepend t)))))
  (setq c-font-lock-keywords-3
	(append c-font-lock-keywords-3
		javadoc-highlighting))
  (setq c++-font-lock-keywords-3
	(append c++-font-lock-keywords-3
		javadoc-highlighting)))
​
(setq c-font-lock-extra-types
      '("FILE" "\\sw+_t" "ibool" "d?u?l*int" "byte" "\\(ib_\\)?u?longlong"))
​
(setq c++-font-lock-extra-types
      '("FILE" "jmp_buf" "\\sw+_t"
	"\\(\\sw+::\\)*\\(\\sw+_type\\|\\(const_\\)?\\(reverse_\\)?iterator\\|s?list\\|\\(multi\\)?\\(map\\|set\\)\\|stack\\|\\(priority_\\)?queue\\)"))
​
;; Make C programming easier.
​
(defun innodb-cc-mode (&optional map)
  "InnoDB adjustments to cc-mode.  In MAP, binds C-c C-c to 'compile."
  (if (and
       (buffer-file-name)
       (string-match "/\\(innobase\\|xtradb\\).*/.*[ihc]\\'"
		     (buffer-file-name)))
      (progn
	(setq
	 mode-name (concat "Ib" mode-name)
	 c-basic-offset 8
	 c-label-minimum-indentation 0)
	(add-to-list 'c-offsets-alist '(c . 0))
	(add-to-list 'c-offsets-alist '(arglist-intro . +))
	(add-to-list 'c-offsets-alist '(label . [0]))))
  (if map
      (define-key map "\C-c\C-c" 'compile)))
​
(add-hook 'c-mode-hook (function (lambda () (innodb-cc-mode c-mode-map))))
(add-hook 'c++-mode-hook (function (lambda () (innodb-cc-mode c++-mode-map))))
​
(add-hook 'java-mode-hook
	  (function
	   (lambda ()
	     (setq c-basic-offset 2)
	     (define-key java-mode-map "\C-c\C-c" 'compile))))
​
(add-to-list 'auto-mode-alist '("\\.ic\\'" . c++-mode))
(add-to-list 'auto-mode-alist '("storage/innobase/.*\\.h\\'" . c++-mode))
```
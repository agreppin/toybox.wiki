## toybox master commit 2c3363f - Mon Jun 3 12:52:28 2024

`$ make defconfig; make menuconfig # and enable pending/toysh`

`$ bash -i ./42ShellTester.sh --reference sh ~/src/toybox/toysh | tee toysh.log`

<pre><font color="#00AF00">.......................................</font><font color="#D70000">x</font><font color="#00AF00">................................</font><font color="#A2734C"><b>~</b></font><font color="#00AF00">..........</font><font color="#D70000">x</font><font color="#00AF00">.</font><font color="#D70000">x</font><font color="#00AF00">......</font><font color="#D70000">x</font><font color="#00AF00">.</font><font color="#D70000">xx</font><font color="#00AF00">..............</font><font color="#D70000">xx</font><font color="#00AF00">......</font><font color="#D70000">xx</font><font color="#00AF00">.........</font><font color="#D70000">xx</font><font color="#00AF00">......</font><font color="#A2734C"><b>~</b></font><font color="#00AF00">.......</font><font color="#D70000">xx</font><font color="#00AF00">....................................</font><font color="#D70000">x</font><font color="#00AF00">.......</font><font color="#D70000">xxxxxxxxxxx</font><font color="#00AF00">.</font><font color="#D70000">x</font><font color="#00AF00">.</font><font color="#D70000">xxxx</font><font color="#00AF00">........................................................</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>minishell/binary/005-binary-test-wrong-path</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  This test purpose is to check if your shell is not able to use binary with a wrong PATH</font>
<font color="#4E4E4E">  We are changing the actual PATH by PATH=NULL</font>
<font color="#4E4E4E">  And executing the commande ls</font>

  Before test:
<font color="#4E4E4E">   1: export PATH=&quot;/&quot;</font>

  STDIN:
<font color="#4E4E4E">   1: ls</font>

  STDOUT:
<font color="#A2734C"><b>  WARNING    might be_empty</b></font>
<font color="#4E4E4E">   1: $TOKEN202406091920_NAME</font>
<font color="#4E4E4E">   2: $TOKEN202406091932_NAME</font>
<font color="#4E4E4E">   3: -</font>
<font color="#4E4E4E">-8&lt;-- cruft removed</font>

<font color="#4E4E4E">  STDERR:</font>
<font color="#4E4E4E">  (no output)</font>

  MISC:
<font color="#D70000">  FAILURE    expected_to_not exit_with_status `0`</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>minishell/builtins/env/errors/002-illegal-option</b></font> <font color="#A2734C"><b>(WARNING)</b></font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that using the builtin `env` with an invalid option results in an error and failure exit status.</font>

  Before test:
<font color="#4E4E4E">   1: rm -f -- &quot;-w&quot;</font>

  STDIN:
<font color="#4E4E4E">   1: env -w</font>

  STDOUT:
<font color="#4E4E4E">  (no output)</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to_not be_empty</font>
<font color="#A2734C"><b>  WARNING    might match_regex `([Ii]nvalid|[Ii]llegal) (option|argument)`</b></font>
<font color="#4E4E4E">   1: env: Unknown option &apos;w&apos; (see &quot;env --help&quot;)</font>

  MISC:
<font color="#00AF00">  SUCCESS    expected_to_not exit_with_status `0`</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>minishell/builtins/exit/errors/002-non-numeric-argument</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that using a non-numeric argument with the builtin `exit` results in the Shell termination and an error on standard error.</font>

  STDIN:
<font color="#4E4E4E">   1: exit abc</font>
<font color="#4E4E4E">   2: ./write_on_stdout TOKEN202406112115</font>

  STDOUT:
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `TOKEN202406112115`</font>
<font color="#4E4E4E">  (no output)</font>

  STDERR:
<font color="#4E4E4E">  (no output)</font>

  MISC:
<font color="#D70000">  FAILURE    expected_to_not exit_with_status `0`</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>minishell/builtins/exit/003-status-of-last-command</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that using the builtin `exit` without any argument results in a Shell termination and the exit status of the previous command.</font>

  STDIN:
<font color="#4E4E4E">   1: ./exit_with_status 42</font>
<font color="#4E4E4E">   2: exit</font>

  STDOUT:
<font color="#00AF00">  SUCCESS    might be_empty</font>
<font color="#4E4E4E">  (no output)</font>

  STDERR:
<font color="#4E4E4E">  (no output)</font>

  MISC:
<font color="#D70000">  FAILURE    expected_to exit_with_status `42`</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/escaping/mixed/globbing/bracket-expansion/002-escaped-inversion-mark</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with an inversion mark `!` or `^` as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;!&apos; &apos;^&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [\!abc]</font>
<font color="#4E4E4E">   2: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [\^abc]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `!@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `[\\^]@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `b@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `d@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `e@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `f@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^!@a@b@c@$`</b></font>
<font color="#A2734C"><b>  WARNING    might match_regex `^[\\^]@a@b@c@$`</b></font>
<font color="#4E4E4E">   1: [!abc]@</font>
<font color="#4E4E4E">   2: [^abc]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/escaping/mixed/globbing/bracket-expansion/003-it-takes-escaped-bracket-as-pattern-character</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that a closing bracket &apos;]&apos; may be escaped in a backet expansion pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [abc\]def]</font>
<font color="#4E4E4E">   2: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [abc\\\]def]</font>
<font color="#4E4E4E">   3: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [abc\\\\\]def]</font>
<font color="#4E4E4E">   4: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [abc\\\\\\\]def]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@` 4 times</font>
<font color="#D70000">  FAILURE    expected_to match_regex `b@` 4 times</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@` 4 times</font>
<font color="#00AF00">  SUCCESS    expected_to match_regex `]@` 4 times</font>
<font color="#D70000">  FAILURE    expected_to match_regex `d@` 4 times</font>
<font color="#D70000">  FAILURE    expected_to match_regex `e@` 4 times</font>
<font color="#D70000">  FAILURE    expected_to match_regex `f@` 4 times</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `def`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^]@a@b@c@d@e@f@$`</b></font>
<font color="#4E4E4E">   1: [abc]def]@</font>
<font color="#4E4E4E">   2: [abc\]def]@</font>
<font color="#4E4E4E">   3: [abc\\]def]@</font>
<font color="#4E4E4E">   4: [abc\\\]def]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/escaping/mixed/globbing/brace-expansion/001-it-does-not-expand-braces-1</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that escaping braces does not result in an expansion process.</font>

  STDIN:
<font color="#4E4E4E">   1: ./write_all_arguments_on_stdout \{1..2} {1\..2} {1.\.2} {1..2\}</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `^[{]1..2}@[{]1..2}@[{]1..2}@[{]1..2}@$`</font>
<font color="#4E4E4E">   1: 1@2@{1..2}@{1..2}@{1..2}@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/quoting/simple-quotes/mixed/globbing/bracket-expansion/001-it-works-1</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that an argument made with quoted and unquoted parts results in bracket pattern expansion.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [&apos;a&apos;]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]a]@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `^a@$`</font>
<font color="#4E4E4E">   1: [a]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/quoting/simple-quotes/mixed/globbing/bracket-expansion/002-it-works-2</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that an argument made with quoted and unquoted parts results in bracket pattern expansion.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;g&apos; &apos;h&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [&apos;a&apos;bc&apos;def&apos;gh]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `b@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `d@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `e@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `f@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `g@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `h@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `bc`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `def`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `gh`</font>
<font color="#4E4E4E">   1: [abcdefgh]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/quoting/mixed/globbing/bracket-expansion/001-it-works-1</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that an argument made with quoted and unquoted parts results in bracket pattern expansion.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [&quot;&quot;&apos;a&apos;&quot;&quot;]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]a]@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `^a@$`</font>
<font color="#4E4E4E">   1: [a]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/quoting/mixed/globbing/bracket-expansion/002-it-works-2</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that an argument made with quoted and unquoted parts results in bracket pattern expansion.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;g&apos; &apos;h&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [&quot;a&quot;bc&apos;def&apos;gh]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `b@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `d@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `e@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `f@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `g@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `h@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `bc`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `def`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `gh`</font>
<font color="#4E4E4E">   1: [abcdefgh]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/quoting/double-quotes/mixed/globbing/bracket-expansion/001-it-works-1</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that an argument made with quoted and unquoted parts results in bracket pattern expansion.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [&quot;a&quot;]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]a]@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `^a@$`</font>
<font color="#4E4E4E">   1: [a]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/quoting/double-quotes/mixed/globbing/bracket-expansion/002-it-works-2</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that an argument made with quoted and unquoted parts results in bracket pattern expansion.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;g&apos; &apos;h&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [&quot;a&quot;bc&quot;def&quot;gh]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `b@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `d@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `e@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `f@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `g@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `h@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `bc`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `def`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `gh`</font>
<font color="#4E4E4E">   1: [abcdefgh]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/builtins/export/errors/003-illegal-option</b></font> <font color="#A2734C"><b>(WARNING)</b></font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that using the builtin `export` with an illegal option results in an error and a failure exit status.</font>

  STDIN:
<font color="#4E4E4E">   1: export -w</font>

  STDOUT:
<font color="#4E4E4E">  (no output)</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to_not be_empty</font>
<font color="#A2734C"><b>  WARNING    might match_regex `([Ii]nvalid|[Ii]llegal) (option|argument)`</b></font>
<font color="#4E4E4E">   1: export: Unknown option &apos;w&apos; (see &quot;export --help&quot;)</font>

  MISC:
<font color="#00AF00">  SUCCESS    expected_to_not exit_with_status `0`</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/builtins/export/mixed/002-export-and-tmp-env-part2</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">   The purpose of this test is to check that modifying the environment for the builtin `export` results in an added environment variable.</font>

  Before test:
<font color="#4E4E4E">   1: unset &quot;TOKEN202406112115_NAME&quot;</font>

  STDIN:
<font color="#4E4E4E">   1: TOKEN202406112115_NAME=TOKEN202406112115_VALUE export TOKEN202406112115_NAME</font>
<font color="#4E4E4E">   2: ./display_env</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `TOKEN202406112115_NAME=TOKEN202406112115_VALUE`</font>
<font color="#4E4E4E">   1: ------------------------------</font>
<font color="#4E4E4E">   2: _=./display_env</font>
<font color="#4E4E4E">   3: OLDPWD=/home/agreppin/src/42ShellTester/tmp</font>
<font color="#4E4E4E">-8&lt;-- cruft removed</font>
<font color="#4E4E4E">  72: ------------------------------</font>
<font color="#4E4E4E">  73: TOTAL ENVIRONMENT VARIABLES: 70</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/builtins/export/options/004-export-n-param</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">   The purpose of this test is to check that using the builtin `export` with option `-n` results in a removed environment variable.</font>

  Before test:
<font color="#4E4E4E">   1: export TOKEN202406112115_NAME=TOKEN202406112115_VALUE</font>

  STDIN:
<font color="#4E4E4E">   1: export -n TOKEN202406112115_NAME</font>
<font color="#4E4E4E">   2: export</font>
<font color="#4E4E4E">   3: ./display_env</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to_not match_regex `TOKEN202406112115_NAME`</font>
<font color="#4E4E4E">   1: declare -x _=&quot;TOKEN202406112115_NAME&quot;</font>
<font color="#4E4E4E">   2: declare -x OLDPWD=&quot;/home/agreppin/src/42ShellTester/tmp&quot;</font>
<font color="#4E4E4E">-8&lt;-- cruft removed</font>
<font color="#4E4E4E">  72: ------------------------------</font>
<font color="#4E4E4E">  73: _=./display_env</font>
<font color="#4E4E4E">  74: OLDPWD=/home/agreppin/src/42ShellTester/tmp</font>
<font color="#4E4E4E">-8&lt;-- cruft removed</font>
<font color="#4E4E4E">  144: ------------------------------</font>
<font color="#4E4E4E">  145: TOTAL ENVIRONMENT VARIABLES: 71</font>

  STDERR:
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/local-variable/mixed/tilde-expansion/001-process-tilde-expansion</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the tilde expansion `~` in variable declaration.</font>

  Before test:
<font color="#4E4E4E">   1: export &quot;HOME=/TOKEN202406112115&quot;</font>

  STDIN:
<font color="#4E4E4E">   1: TOKEN202406112115=~</font>
<font color="#4E4E4E">   2: ./write_on_stdout TILDE:$TOKEN202406112115</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to_not match_regex `TILDE:~`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `TILDE:/TOKEN202406112115`</b></font>
<font color="#4E4E4E">   1: TILDE:~</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/not/001-simple-opposit-match</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with the inversion mark `!` or `^`. The expected behavior is the reversion of the following pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;1&apos; &apos;Z&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;def&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [!a1Z]</font>
<font color="#4E4E4E">   2: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [^a1Z]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `d@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `e@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `f@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `def@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^d@e@f@$`</b></font>
<font color="#4E4E4E">   1: [!a1Z]@</font>
<font color="#4E4E4E">   2: [^a1Z]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/not/002-simple-opposite-range</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with the inversion mark `!` or `^`. The expected behavior is the reversion of the following pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;z&apos; &apos;1&apos; &apos;2&apos; &apos;3&apos; &apos;42&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [!a-z]</font>
<font color="#4E4E4E">   2: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [^a-z]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `1@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `2@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `3@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `42@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^1@2@3@$`</b></font>
<font color="#4E4E4E">   1: [!a-z]@</font>
<font color="#4E4E4E">   2: [^a-z]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/range-pattern/004-ascii-range-2</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with the following pattern `[1-z]`.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;2&apos; &apos;a&apos; &apos;B&apos; &apos;c&apos; &apos;Z&apos; &apos;]&apos; &apos;[&apos; &apos;[1-z]&apos; &apos;1-z&apos; &apos;-&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [1-z]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `2@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `B@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `Z@`</font>
<font color="#00AF00">  SUCCESS    expected_to match_regex `]@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `[[]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `-@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `1-z@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]1-z]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^2@B@Z@[[]@]@a@c@$`</b></font>
<font color="#4E4E4E">   1: [1-z]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/range-pattern/001-alpha-range</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with the following pattern `[a-z]`.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;f&apos; &apos;z&apos; &apos;A&apos; &apos;1&apos; &apos;[a-z]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [a-z]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `f@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `z@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `A@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `1@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]a-z]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^a@f@z@$`</b></font>
<font color="#4E4E4E">   1: [a-z]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/range-pattern/003-ascii-range-1</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check if the bracket expansion works with the following pattern []-z].</font>
<font color="#4E4E4E">  One test use the following range which is the default range for bash:</font>
<font color="#4E4E4E">  &lt; &gt; , ; : ! &apos; &quot; ( ) [ ] { } @ $ \ # % 1 2 3 4 5 6 7 8 9 a A b B c C d D e E f F g G h H i I j J k K l L m M n N o O p P q Q r R s S t T u U v V w W x X y Y z</font>
<font color="#4E4E4E">  The other use the ascii value, which does make more sense.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;2&apos; &apos;a&apos; &apos;B&apos; &apos;c&apos; &apos;Z&apos; &apos;[&apos; &apos;]&apos; &apos;[]-z]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout []-z]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#00AF00">  SUCCESS    expected_to match_regex `]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `2@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `B@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `Z@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `[[]@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]]-z]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^]@a@c@$`</b></font>
<font color="#4E4E4E">   1: []-z]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/range-pattern/002-numeric-range</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with the following pattern `[0-9]`.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;4&apos; &apos;2&apos; &apos;1&apos; &apos;9&apos; &apos;a&apos; &apos;C&apos; &apos;[0-9]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [0-9]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `1@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `2@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `4@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `9@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `C@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]0-9]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^1@2@4@9@$`</b></font>
<font color="#4E4E4E">   1: [0-9]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/single-char-pattern/002-closing-bracket-char</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with a closing bracket `]` as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;]&apos; &apos;[]]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout []]</font>

  STDOUT:
<font color="#00AF00">  SUCCESS    expected_to match_regex `]@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]]]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^]@$`</b></font>
<font color="#4E4E4E">   1: []]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/single-char-pattern/003-opening-bracket-char</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with an opening bracket `[` as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;[&apos; &apos;[[]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [[]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `[[]@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[][[]]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^[[]@$`</b></font>
<font color="#4E4E4E">   1: [[]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/single-char-pattern/001-single-char</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with a single character as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;[a]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [a]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `b@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]a]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^a@$`</b></font>
<font color="#4E4E4E">   1: [a]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/multi/003-reverse-multi-hard</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check how the value inside multiple brackets are parsed with bracket as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;][&apos; &apos;a[&apos; &apos;1[&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [!]az][[]</font>
<font color="#4E4E4E">   2: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [^]az][[]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `1[[]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `][[]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a[[]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^1[[]@$`</b></font>
<font color="#4E4E4E">   1: [!]az][[]@</font>
<font color="#4E4E4E">   2: [^]az][[]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/multi/004-simple-bracket+char+range</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to control if 2 patterns splited by a minus characters can be match.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a-0&apos; &apos;a-1&apos; &apos;a-2&apos; &apos;b-0&apos; &apos;b-1&apos; &apos;b-2&apos; &apos;Z-0&apos; &apos;Z-1&apos; &apos;Z-2&apos; &apos;a1&apos; &apos;Z9&apos; &apos;D4&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [aZ]-[1-9]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a-1@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `a-2@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `Z-1@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `Z-2@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a-0@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `b-0@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `b-1@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `b-2@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a1@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `Z9@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `D4@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^Z-1@Z-2@a-1@a-2@$`</b></font>
<font color="#4E4E4E">   1: [aZ]-[1-9]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/multi/002-reverse-range-and-chars</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that brackets expansion works with 2 patterns.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a4&apos; &apos;a3&apos; &apos;a2&apos; &apos;a42&apos; &apos;a[42]&apos; &apos;z4&apos; &apos;z3&apos; &apos;z2&apos; &apos;z42&apos; &apos;z[42]&apos; &apos;42&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [!a-y][42]</font>
<font color="#4E4E4E">   2: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [^a-y][42]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `42@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `z4@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `z2@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `z3@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `z42@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `z[[]42]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a3@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a42@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a[[]42]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^42@z2@z4@$`</b></font>
<font color="#4E4E4E">   1: [!a-y][42]@</font>
<font color="#4E4E4E">   2: [^a-y][42]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/simple-pattern/004-multi-bracket-multi-char</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to match a file name which contain a bracket as first character.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch 00 01 02 03 04 05 06 07 08 09 10 11 12 13 14 15 16 17 18 19 20 21 21 23 24 25 26 27 28 29 &apos;]&apos; &apos;[&apos; &apos;[12][34]&apos; &apos;1234&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [12][34]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `13@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `14@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `23@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `24@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `0[0-9]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `1[0-2]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `1[5-9]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `2[0-2]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `2[5-9]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `[[]@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `]@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]12][[]34]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `1234@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^13@14@23@24@$`</b></font>
<font color="#4E4E4E">   1: [12][34]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/simple-pattern/003-brackets-as-pattern</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with an opening bracket `[` and a closing bracket `]` as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;[&apos; &apos;]&apos; &apos;a&apos; &apos;Z&apos; &apos;[][]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [][]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `[[]@`</font>
<font color="#00AF00">  SUCCESS    expected_to match_regex `]@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `a@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `Z@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]][[]]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^[[]@]@$`</b></font>
<font color="#4E4E4E">   1: [][]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/bracket-expansion/simple-pattern/001-simple-list</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that the brackets expansion works with a simple list of characters as pattern.</font>

  Before test:
<font color="#4E4E4E">   1: rm -rf &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   2: mkdir &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   3: cd &quot;./test_globbing&quot;</font>
<font color="#4E4E4E">   4: touch &apos;a&apos; &apos;b&apos; &apos;c&apos; &apos;d&apos; &apos;e&apos; &apos;f&apos; &apos;[bca]&apos;</font>

  STDIN:
<font color="#4E4E4E">   1: /home/agreppin/src/42ShellTester/tmp/write_all_arguments_on_stdout [bca]</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `a@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `b@`</font>
<font color="#D70000">  FAILURE    expected_to match_regex `c@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `d@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `e@`</font>
<font color="#00AF00">  SUCCESS    expected_to_not match_regex `f@`</font>
<font color="#D70000">  FAILURE    expected_to_not match_regex `[[]bca]@`</font>
<font color="#A2734C"><b>  WARNING    might match_regex `^a@b@c@$`</b></font>
<font color="#4E4E4E">   1: [bca]@</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

----------------------------------------------------------------

<font color="#D0CFCC"><b>42sh/globbing/brace-expansion/errors/004-invalid-pattern-4</b></font> <font color="#D70000">(FAILED)</font>

  Description:
<font color="#4E4E4E">  The purpose of this test is to check that invalid braces expansion patterns does not result in error.</font>

  STDIN:
<font color="#4E4E4E">   1: ./write_on_stdout {Q..C..1}</font>

  STDOUT:
<font color="#D70000">  FAILURE    expected_to match_regex `^{Q..C..1}$`</font>
<font color="#4E4E4E">   1: write on stdout</font>

  STDERR:
<font color="#00AF00">  SUCCESS    expected_to be_empty</font>
<font color="#4E4E4E">  (no output)</font>

  MISC:
<font color="#00AF00">  SUCCESS    expected_to exit_with_status `0`</font>

Total tests: 265
Total failed tests: 31
Total pending tests: 3
</pre>
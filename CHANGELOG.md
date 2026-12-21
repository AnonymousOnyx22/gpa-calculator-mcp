# Changelog

## 0.1.11

- Expand npm search keywords for Claude, Cursor, and Windsurf.
- Link canonical homepage and Free Student MCP Suite docs at brightspacemcp.com.

## 0.1.10

- Update dependencies, including the MCP SDK (1.32.3), TypeScript 7.1 and Vitest 5.1.

- needed_on_final returns a new final_grade_scenarios field with the score needed on the final for each of A, B and C on the chosen scale, side by side. A letter the scale does not have, such as B on the uk-classification scale, is left out. The text answer and the existing fields are unchanged.
- weighted_grade no longer shows a literal backslash n in its text answer. The line breaks now render as real line breaks. The numbers and fields are unchanged.
- calculate_gpa takes an optional replace_repeats. When true, a course listed more than once counts only its last attempt, for schools that replace an earlier grade when a course is retaken. The replaced attempts come back in a new replaced_courses field and in a "Replaced by a later attempt:" line. Without it nothing changes.

## 0.1.9

- calculate_gpa now gives a clearer error when transcript_csv has only P, NP or W rows. It names the rows and suggests passing courses with a letter or percentage grade, or a transcript_csv that includes graded rows.

## 0.1.8

- calculate_gpa takes an optional drop_lowest, the number of lowest graded courses to leave out of the GPA, for schools that drop the lowest course. The dropped courses come back in a new dropped_courses field and in a "Dropped as the lowest:" line. Without it nothing changes.
- calculate_gpa now returns excluded_courses, the P, NP and W courses left out of the GPA with their credits and grade, and gpa_credits, the graded credits the GPA is based on. The GPA and every existing field are unchanged.
- calculate_gpa now reads transcript_csv headers it did not know before, so a portal export with columns like Course Title, Final Grade and Credit Hours in any order parses as it is. A header row with no credits or grade column now gets an error that names the column instead of a parse failure further in.
- calculate_gpa now reads P, NP and W grades in transcript_csv instead of failing the import. Those rows are left out of the GPA and named in a "Not counted in the GPA:" line, except a P on the australia-hd scale, where P is a graded pass and still counts. The existing tools, their parameters and every number they return are unchanged.
- Added a convert_gpa_scale tool that reads a GPA as a share of the top grade point on its own scale and returns the nearest band on a target scale, so a US 4.0 GPA can be read as a UK class or an Australian grade. With no target scale it covers the UK classification and Australian 7.0 scales. The existing tools, their parameters and every number they return are unchanged.

## 0.1.7

- calculate_gpa takes an optional transcript_csv: a transcript pasted as CSV with a column each for the course name, the credits and the grade, and an optional one for a credit multiplier. A header row is optional and the columns can be in any order. Pass it instead of courses; if you pass both, courses is used.
- A transcript_csv with credits that are not a number above zero, a credit multiplier that is not a number above zero, or no courses at all gets a clear error that names the value and says what to pass.
- calculate_gpa now returns a clear error when a course is missing a grade or has credits of 0 or less, naming the course and saying what to pass. Errors still pass through exactly as written, with no prefix.
- Added an example prompt line to every tool in llms.txt, so the registry listing shows the question each tool answers next to its example call. The tools, their parameters and every number they return are unchanged.
- Added an example prompt column to the README tool table, so each tool's intended question shows next to its name and parameters. The tools and their outputs are unchanged.
- Tightened the npm description so the search snippet leads with gpa calculator mcp, works offline with no account, and the main things it does: calculate GPA, CGPA and SGPA, a weighted GPA, weighted grades and final grades, plan a target GPA, work out the grade needed on the final, and convert letter grades. The tools and their outputs are unchanged.
- Added a CGPA example to the README first screen, next to the finals, term GPA and grade conversion examples, so the cumulative GPA question calculate_gpa answers with prior_gpa is easy to find. The tools and their outputs are unchanged.

## 0.1.6

- The README header now shows the project's GitHub star count. Nothing changed in the tools.

## 0.1.5

- The scale parameter on calculate_gpa, convert_grade, needed_on_final, target_gpa_planner and plan_courses is now an enum of the six scale ids, so the JSON schema lists every valid id and an unknown id is rejected before the tool runs. The ids, the default of us4 and every number returned are unchanged.

- Fixed two FAQ numbers in llms.txt that no longer matched the code. The lowest passing band on the us4 scale is 63 to 66 percent, and the weighted grade example says the grade so far is 76 percent, which banks 38 of the 100 points the course is worth. Added a test that checks the llms.txt FAQ numbers against what the tools return.

## 0.1.4

- Added a plan_courses tool that takes the upcoming courses, each with its credits, and returns the GPA those credits need plus the lowest letter in each course that keeps the plan on track. target_gpa_planner answers the same question as one GPA for a block of credits, so a question about four classes now has a per course answer. The existing tools, their parameters and every number they return are unchanged.

- calculate_gpa now takes an optional credit_multiplier on each course for a weighted GPA. A course with a multiplier other than 1 counts for more of the weighted GPA, so an AP class that counts 1.1 times the credits can be passed as credit_multiplier 1.1. The term GPA and every number the tool already returned keep their old meaning, and a new weighted_gpa field, a weighted_credits field and per course weighted fields are returned only when a multiplier is used. The tool names and the other parameters are unchanged.

- Every tool now has an output schema and returns the numbers as fields next to the text answer, so a script or a registry listing can read the numbers without taking them out of the sentence. Each tool gives the fields it returns, for example term_gpa for calculate_gpa, needed_percent for needed_on_final and current_grade for weighted_grade. The tool names, the parameters and the words each tool returns are unchanged, and a client that only reads the text still gets the same answer.
- Listed the fields each tool returns in llms.txt and glama.json, and added a test that keeps those lists in step with the output schemas in the code.
- Added a test file that checks the structured output over a real MCP client. It calls every tool, checks that the fields match the output schema, and checks the numbers for each tool.

- Added a test file that keeps the README in step with the code. It checks the tool table against the tool list, the three example prompts against the example prompt that each tool description ends with, the numbers the README quotes against what the tools return, and the grade scale table against the scale tables in the code. A README that drifts from the code now fails the test suite. The tools, the parameters and the numbers the tools return are unchanged.
- Fixed three parts of the README that no longer matched the code. The first example prompt now asks the question the needed_on_final tool carries, the lowest passing band on the us4 scale is 63 to 66 percent instead of 60 to 66, and the weighted grade example says the grade so far is 76 percent, which banks 38 of the 100 points the course is worth. The uk-classification row now says that a first is worth 4.0 grade points.

- Added install configs for ChatGPT, Cursor and VS Code Copilot to the README. The install section now has a part for each app with the config file that app reads, so people who look for this server by cursor mcp, copilot mcp or chatgpt mcp find the steps they need. The tools, the parameters and the numbers the tools return are unchanged.
- calculate_gpa now stops with an error when only one of prior_gpa and prior_credits is passed. Before this the half request was quietly dropped, so the student got a term GPA with no sign that the earlier terms were left out. The error says which of the two is missing. The tool names, the parameters and the numbers the tools return are unchanged, and passing both still gives the cumulative GPA.
- Added the search terms students actually type to the keywords in package.json: cgpa, cgpa calculator, sgpa, sgpa calculator, target grade and target grade calculator. The list before this had 34 keywords and none of them covered a cumulative GPA, a semester GPA or a target grade calculator, so a search for those words found nothing. The npm description now names CGPA, SGPA and the target grade as well, and the server.json description was rewritten to fit inside the 100 character registry limit.
- The calculate_gpa tool description now says which number is the term GPA and which is the cumulative GPA, so a question about a CGPA or an SGPA lands on the right tool. The tool names, the parameters and the numbers the tools return are unchanged.
- Added a test that keeps cgpa, sgpa and target grade calculator in the keywords, so the search terms cannot quietly disappear. No code changes to the math.

- The `needed_on_final` tool now takes a target letter grade. Pass `target_letter` with something like "B+" or "2:1" and the tool looks the cutoff up in the scale table, so it can tell you what you need on the final for a grade instead of a number. The tool also takes a `scale` id, which says which table the cutoff comes from. `target_percent` is still there and still works on its own, and if you pass both the tool works to the higher of the two. The tool names and the other parameters are unchanged.
- Fixed the weighted_grade tool, which used to rescale the weights you pass in. A weight is a percentage of the whole course, so the course total of 100 percent is used and the parts are never rescaled. Passing only the parts you know, for example 20 percent quizzes and 30 percent labs, now reports a worst finish of 38 percent instead of 76 percent. The grade so far is the points you have out of 100, and the average on the marked work is reported next to it. Weights that add up to more than 100 percent are now an error. The tool names and parameters are unchanged.
- Pinned the node version numbers in one place. package.json keeps `engines` at node 20 or newer for people who install the server, and now also has a `devEngines` block that asks for the node range the test runner wants, which is node 22.12 or newer on the 22 and 24 release lines or 26 and later. The README has a new Node version section that gives both floors in a table, and a new test file checks that package.json, the README and the installed test runner still agree. No code changes and no dependency changes.
- Ran npm outdated before finishing. Every dependency was already on its latest release, so nothing was bumped and package-lock.json stayed as it was.
- Added three more grade scales: `uk-classification` for UK degree classes (a first, a 2:1, a 2:2 and a third, with a plain mapping to grade points), `australia-hd` for the common Australian 7.0 scale (HD, D, C and P), and `weighted-5.0` for a US weighted 5.0 top (the us4 cutoffs, one point higher above F, so A is 5.0). Mirrored the new tables into llms.txt and glama.json and the README scale table, lifted the GPA bounds from 5 to 7 so the 7.0 scale fits, and matched the tables and bounds in the tests. Tool names and parameters are unchanged.
- Added a test that asks the server for its own tool list over an in memory link and checks that llms.txt and glama.json list the same tools in the same order, so a tool cannot ship undocumented.
- Updated the development dependencies to the current releases: TypeScript 7.0.2, Vitest 5.0.5 and the Node type definitions 26.6.5. TypeScript 7 does not pick up the packages in node_modules/@types on its own, so tsconfig.json now names the node types. package-lock.json was regenerated to match. The server code and the tool list did not change.
- Added a test that keeps package-lock.json in step with package.json and keeps the node types in tsconfig.json.
- Listed all six tools with their parameters and one example call in llms.txt, and added the same tool list with parameters, examples and the three grade conversion tables to glama.json. Both files now carry the offline, no account claim word for word. Added a test that keeps the two files in step with the code.
- Rewrote the npm description and reordered the keywords around the phrase "gpa calculator mcp", and matched the description in server.json, glama.json and llms.txt. Added a test that keeps the phrase in place and keeps the server.json description inside the registry limit. No code changes.
- Rewrote every tool description to name its concrete inputs and end with one example prompt, and gave every parameter its own description. Tool names and parameters are unchanged. Added tests that check this stays true.

## 0.1.3

- Add Brightspace and Canvas MCP usage section to README

## 0.1.2

- Small fixes and clearer docs

## 0.1.1

- Audit llms.txt and glama.json so every tool appears with parameters and 
- Run npm outdated, bump dependencies and confirm the test suite passes be
- Not in npm top 40 for "gpa calculator mcp"
- Add a test asserting package.json, server.json and the registry all read 0.1.0
- Rename tools and rewrite descriptions with concrete inputs and one example prompt each
- Rebuild the README first screen as an install block plus three example prompts
- Rank for 'gpa calculator mcp' by rewriting package.json description and keywords
- Shorten the server.json description to 100 characters (it is 132)
- keywords, search-rank, listing

## 0.1.0

- First release. Offline GPA, grade conversion, final exam and target GPA tools, with tests.

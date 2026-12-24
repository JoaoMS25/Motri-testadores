# Brief: Mestri (avaliação em Educação Física, funciona offline, sem conta)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.
Only the app context and the goal change.

## The app
Mestri (formerly called Motri) is a web app (also wrapped as a phone app) for Physical Education teachers in Portugal.
A teacher creates classes (turmas), adds students, assesses each sport (matéria) by ticking
success criteria per level (Introdutório / Elementar / Avançado), records FITescola fitness tests,
and the app computes the term grades (pauta) and makes PDF reports.
The whole interface is in European Portuguese only. That is expected: do not report
"the app is not in my language" as an issue. Do report Portuguese text that is cut off,
overlaps, wraps badly, or that a teacher of your persona would not understand.

## Out of scope
- Never create an account, sign in, ask for an e-mail code or sync (Definições → Conta).
  The app works fully without an account; every Pro feature is open in this build.
- Never use "Apagar todos os dados", "Apagar conta" or restore a backup.
- Ignore the student area (Entrar com código de aluno): it needs a code from a real teacher.
- Never send feedback ("Enviar feedback", "Opinião", "Reportar problema" or similar): the app talks to
  the real server that real teachers use. Report problems only in your final report.
- Never start a Pro trial, subscription or payment, and never tap "Entrar" or "Já tem conta?".
- Always start with "Experimentar com exemplo" or "Criar a primeira turma": the data stays on this phone only.

## Start
On the first screen you can choose "Criar a primeira turma" (empty app) or
"Experimentar com exemplo" (example classes already filled in). Follow your persona:
a new or careful user reads the welcome screens; an impatient one taps "Saltar".
To add students, the class screen accepts a pasted list, one name per line, for example:
Ana Silva / Bruno Costa / Carla Mendes / Diogo Ferreira / Eva Rodrigues (type them one per line).

## Flows to cover (as your persona's goal allows)
1. First use: welcome → create a class (year 5.º to 12.º) → add students.
2. Main action: assess one sport (e.g. Voleibol) for several students, ticking criteria.
3. Grades: open the pauta of the class and the reason behind one grade.
4. Output: export one PDF (pauta or student report) and come back to the app.

## Extra checks for this app
- Grid screens with many students and criteria: horizontal scrolling, sticky names, cut labels.
- Level colours and badges: readable in dark mode and with your colour settings.
- The bottom menu and floating buttons: never covering content or the home bar.

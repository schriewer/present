# Release checks

Open the actual file offline at 100% zoom. Use CSS viewport dimensions 1366×768 and 1280×720. Run the workflow in SKILL.md at both sizes before delivery. No package installation is necessary.

## Required for every deck

- Check every state before clicking, with no automatic scrolling. Compare the viewport and dialog bounds with button and content rectangles. Check scroll offsets, scroll dimensions, visible focus, disabled controls and the active overview entry. Review screenshots after animations settle. Look for text crossing panel boundaries, overlaps, tiny labels and inconsistent alignment even if nothing scrolls.
- Exercise all overview entries, paging in both directions, Escape, close, help, jump to first and last, invalid numbers, fullscreen and presenter controls. Confirm the next reveal or title, timer pause and reset. Verify graceful behavior if popups or fullscreen are unavailable.
- Check normal and reduced motion. Check narrow width and swipe navigation. At narrow widths allow vertical reading, keep controls usable and avoid horizontal overflow. Check print preview for one landscape page per slide with all reveals visible, no controls or notes and no blank pages.
- Check console errors, requests, broken source links and leftover sample content. Do not follow external links during offline testing. Report any browser-specific checks that could not be completed.

## Additional mandatory regression for template changes

Use temporary copies only. Cycle the four example layouts to create 15 slides with distinct German headings of 72–92 characters. Keep three steps on each reveal slide. Check all 27 states forward and backward with buttons and keys, every jump, and all 15 overview entries together on one page at both sizes. Repeat with at least 31 slides to force pagination. Verify numbering, current-page selection, first and last page boundaries, and access to every entry without scrolling. Also exercise the eight additional layouts, technical code sample and each theme. Remove temporary artifacts from the delivery.

Record results per size and disclose anything unverified. Correct failures at their source. Never hide overflow, crop headings or disable zoom to pass a check.

## Reproducible test headings

Use these headings in order. For the 31-slide case cycle them and append the slide number to repeated headings.

1. Wie das Projektteam die schrittweise Umstellung der Anwendungen gemeinsam vorbereitet
2. Warum die Reihenfolge der Umstellung von den Abhängigkeiten zwischen den Anwendungen abhängt
3. Wie wir die wichtigsten Arbeitsabläufe vor dem ersten Probelauf überprüfen
4. Welche Voraussetzungen die beteiligten Fachbereiche für den Pilotbetrieb schaffen
5. Wer bei einer Störung die Entscheidung über die Rückkehr zum bisherigen System trifft
6. Wie wir die Erfahrungen aus dem ersten Test für die nächste Umstellung nutzen
7. Welche Daten beim Wechsel vollständig und unverändert erhalten bleiben müssen
8. Wie die Fachbereiche ihre Rückmeldungen während des Probebetriebs dokumentieren
9. Warum ein gemeinsamer Zeitplan die Abstimmung mit dem Kundendienst erleichtert
10. Welche offenen Fragen das Projektteam vor der Freigabe gemeinsam klären muss
11. Wie wir die Ergebnisse der beiden Testdurchläufe miteinander vergleichen
12. Wann der technische Bereitschaftsdienst über den nächsten Schritt informiert wird
13. Welche Aufgaben nach dem erfolgreichen Abschluss der Umstellung noch offen sind
14. Wie wir die Erkenntnisse aus dem Pilotbetrieb an weitere Teams weitergeben
15. Was die Verantwortlichen für den Start der nächsten Projektphase entscheiden müssen

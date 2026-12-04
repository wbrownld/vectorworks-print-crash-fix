# Vectorworks crashes when printing on Windows

If Vectorworks crashes when you try to print or open **Printer Setup**, try clearing the drawing’s saved print settings. This worked for me on Windows.

1. Open the affected drawing in Vectorworks and save a backup copy.
2. [Download `Clear_Print_Settings.txt`](https://raw.githubusercontent.com/wbrownld/vectorworks-print-crash-fix/main/Clear_Print_Settings.txt). If it opens as plain text in your browser, save it as a `.txt` file.
3. With the affected drawing active, choose **Tools → Plug-ins → Run Script**.
4. Select `Clear_Print_Settings.txt` and click **Open**. Vectorworks displays **Script Complete.** when the script runs.
5. Open **File → Print** again. Check the printer and paper size before printing, then save the drawing with the corrected settings.

[Original Vectorworks forum discussion and script](https://forum.vectorworks.net/topic/104749-vw-crashes-when-trying-to-print/#comment-456635)

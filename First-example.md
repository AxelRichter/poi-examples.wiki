# Replace text in text runs of a XWPFDocument

## Problem description


## Code

```java
    public List<XWPFRun> replace(XWPFParagraph paragraph, String marker, String newText) {
        XWPFRun run;
        String text;
        XWPFRun prevRun;
        String prevText;
        XWPFRun nextRun;
        List<XWPFRun> nextRuns;
        XWPFRun midRun;
        String nextText;
        String leftOverlap;
        String rightOverlap;
        String midPartText;
        String partOfMarker;

        List<XWPFRun> resultRuns = new ArrayList<XWPFRun>();
        List<XWPFRun> runs;

        if (paragraph.getText().contains(marker)) {
            runs = paragraph.getRuns();
            for (int i = 0; i < runs.size(); i++) {
                run = runs.get(i);
                text = run.getText(0); if (text == null) text = "";
                if (text.contains(marker)) { //
                    run.setText(text.replace(marker, newText), 0);
                    resultRuns.add(run);
                } else if (i > 0) {
                    prevRun = runs.get(i - 1);
                    prevText = prevRun.getText(0); if (prevText == null) prevText = "";
                    leftOverlap = s1EndsWithLeftPartOfS2(prevText, marker);
                    if (!"".equals(leftOverlap)) {
                        if ((leftOverlap + text).startsWith(marker)) {
                            partOfMarker = marker.substring(leftOverlap.length());
                            prevRun.setText(replaceAtEnd(prevText, leftOverlap, newText), 0);
                            resultRuns.add(prevRun);
                            run.setText(replaceAtBegin(text, partOfMarker, ""), 0);
                        } else {
                            nextRuns = new ArrayList<XWPFRun>();
                            rightOverlap = "";
                            for(int j = i ; j < runs.size(); j++) {
                                nextRun = runs.get(j);
                                nextRuns.add(nextRun);
                                nextText = nextRun.getText(0); if (nextText == null) nextText = "";
                                rightOverlap = s1StartsWithRightPartOfS2(nextText, marker);
                                if (!"".equals(rightOverlap)) break;
                            }
                            if (!"".equals(rightOverlap) && nextRuns.size() > 0) {
                                midPartText = "";
                                for (int k = 0; k < nextRuns.size() - 1; k++) {
                                    midRun = nextRuns.get(k);
                                    String midRunText = midRun.getText(0); if (midRunText == null) midRunText = "";
                                    midPartText += midRunText;
                                }
                                if ((leftOverlap + midPartText + rightOverlap).equals(marker)) {
                                    prevRun.setText(replaceAtEnd(prevText, leftOverlap, newText), 0);
                                    resultRuns.add(prevRun);
                                    for (int k = 0; k < nextRuns.size() - 1; k++) {
                                        midRun = nextRuns.get(k);
                                        midRun.setText("", 0);
                                    }
                                    nextRun = nextRuns.get(nextRuns.size() - 1);
                                    nextText = nextRun.getText(0); if (nextText == null) nextText = "";
                                    nextRun.setText(replaceAtBegin(nextText, rightOverlap, ""), 0);
                                }
                            }
                        }
                    }
                }
            }
        }
        return resultRuns;
    }
```

<!-- language: java -->
    private String s1EndsWithLeftPartOfS2(String s1, String s2) {
        String overlap = "";
        for (int i = 0; i < s2.length(); i++) {
            if (s1.endsWith(s2.substring(0, i+1))) {
                overlap = s2.substring(0, i+1);
            }
        }
        return overlap;
    }

https://github.com/AxelRichter/poi-examples/blob/main/src/main/java/arichter/examples/apache/poi/wp/ReplaceTextInRuns.java



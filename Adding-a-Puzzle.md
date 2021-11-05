Things to check off after adding a new puzzle:

* source changes
  * increase the maximum (and, if necessary, minimum) points for the region in the source
  * add the LLP to source comments at the start
  * look for and necessary post- rules, particularly ones that need poss-d;
  * add to the region's missed- rule
  * check for possible nudges, particularly if the flip-object is plural e.g. "lumps" should check "lump" as well.
  * check for mistakes, including pluralized or depluralized
* check for any possible red writing and add it
* add to scannotes if it is a double-anagram e.g. race acre/care
* puzzle validation
  * logsync.txt needs an entry
  * reds.txt needs an entry
  * run logsync.py to make sure
  * recheck pos.py (answer)
* testing framework/RBR file
  * increase the MAX, CURMAX and, if necessary, CURMIN for the region in the RBR file
  * add test cases for the new puzzle solving, along with nudges, scannotes, red writing, mistakes, etc.
  * add slider test
* mistakes in the mistakes.i7x file
* walkthrough stuff
  * update walkthrough.txt. Remember to ROT13 last lousy points.
  * update wmet.txt and run wmet.pl. Look to see if you've established new maximums.
  * update logic invisiclues with invis.pl rl e, then invis.pl rl
  * update logic invisiclues with invis.pl roi e, then invis.pl roi

Optional to study event distributions and the effect of gamma/hadron separation cuts.

Allows to:

- propagate 'data trees' from mscw_energy into effective area output file
- adds tree with gamma/hadron separation variable (MVA) and cut class to output file.

This produces significantly larger effective area output files (reason why this is switched off by default). To switch this feature on, add to the effective area runparameter file:

```
* WRITEEVENTDATATREE TRUE
```

To use it, open the effective area output file and 

```
// 1. Events passing gamma/hadron separation cut and direction cut
fEventTreeCuts->Draw("MVA", "Class==5" );

// 2. Events passing gamma/hadron separation cut and not direction cut
fEventTreeCuts->Draw("MVA", "Class==0" );

// 3. Events before gamma/hadron separation cut and before direction cut
fEventTreeCuts->Draw("MVA", "Class==0||Class==7||Class==5", "");

// to plot different parameters against each other, first friend the data and cuts tree
data->AddFriend("fEventTreeCuts");

// then e.g.
data->Draw("fEventTreeCuts.MVA:MSCW", "MSCW>-2.&&MSCW<5.");
```

Cut classes:

- 2: events **not** passing the fiducial area cut
- 3: events **not** passing the minimum event quality cut
- 4: events **not** passing the cut on minimum number of telescopes (per telescope type)
- 6: events **not** passing the requirements on energy reconstruction quality
- 5: isGamma() and directionCut (a gamma-ray candidate passing the direction cut)
- 7: !isGamma() (not a gamma-ray candidate)
- 0: isGamma() and not directionCut (a gamma-ray candidate **not** passing the direction cut)

To select all gamma-ray candidates (independent of their direction): 

```
(fEventTreeCuts.Class==5||fEventTreeCuts.Class==0)
```
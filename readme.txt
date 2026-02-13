
Data for reviewers of MWTL

The above three files are the data and performance viewing codes 
before and after cancellation in three different scenarios.

Load the data before and after cancellation and obtain performance 
analysis by running the "Spectrum_EVM_BER" in each folder.

The functions in the file can show you the spectrum of the data before 
and after cancellation, EVM, constellation diagram and BER.

The code defaults to viewing the EVM and BER performance of the 
proposed method. 
If you want to see the performance of the comparison method, you 
can modify the code on line 41:

"RxBB = digFreCon(Correct_SHXMP , fs, -fc_target);"

Just modify the "Correct_SHXMP" to the data you want to view.
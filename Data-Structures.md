The data structure we decided to go forward with is the traditional vector of type string [vector<string>]. Each valid word is read in from the word bank text file provided and stored inside the vector. To see if a players submission is a valid word it is compared against every word inside of the vector. For a trivial game such as this that's not an issue, however, for a much larger project another data structure of some sort would have been chosen (if time allowed).

The reason for choosing a vector is due to two primary reasons:
1) Our familiarity with this particular data structure
2) For a project of this size there isn't much of performance hit for using it. 
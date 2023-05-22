The following file formats are supported:
  * CDF ([example](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/aliases_cdf_json/))
  * Clear Ballot  ([example](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/cleal_ballot_kansas_primary/))
  * Dominion ([example](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/dominion_alaska/))
  * ES&S ([example](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/aliases_ess_xlsx/))
  * Hart ([example](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/hart_cedar_park_school_board/))
  * CSV ([example](https://github.com/BrightSpots/rcv/tree/develop/src/test/resources/network/brightspots/rcv/test_data/generic_csv_test/))

## CSV Format
The CSV Format is designed for use with Google Forms and Qualtrics, and looks like:

| VoterID | Ann | Bob | Cyd |
| ------- | ------ | ------ | ------ |
| AD2F7 | 2 | 3 | 1 |
| … | … | … | … |

Our intention is to expand this format to be easy-to-write for a wide variety of use cases. Open an Issue if your use case is not supported.
See https://github.com/BrightSpots/rcv/issues/549 for additional discussion.
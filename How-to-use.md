Below is a code sample that illustrates usage of all interface members. There are two specializations of the bidirectional map: `BidirectionalMap` which uses `std::map` internally and `BidirectionalUnorderedMap` which uses `std::unordered_map` internally. Interface for both specializations is the same, but `BidirectionalUnorderedMap` is generally faster. 

You may find more detailed specification of methods by looking at unit tests which (hopefully) cover all functionality.

To use classes, simply include `BidirectionalMap.h` header. Classes are defined in `MapSpecial` namespace.

	#include "BidirectionalMap.h"

	using namespace MapSpecial;

	BidirectionalUnorderedMap<int, std::string> bum; // creates map of int-string pairs

	bum.Insert(1, "Dora"); // insert a new pair
	bum.Insert(2, "Matej"); // insert a new pair

	std::cout << bum[2].c_str() << std::endl; // output second value paired with first value 2
	std::cout << bum["Dora"] << std::endl; // output first value paired with second value "Dora"

	bum.Change(3, "Matej"); // change the first value in an existing pair that has second value "Matej"
	bum.Change(1, "Vedran"); // change the second value in an existing pair that has first value 1

	bum.Remove("Vedran"); // remove pair that has second value "Vedran"
	bum.Remove(3); // remove pair that has first value 3

	bum.Insert(3, "Vedran");

	std::cout << bum.Exists(3) << std::endl; // check that a pair with value 3 exists
	std::cout << bum.Exists("Dora") << std::endl; // check that a pair with value "Dora" exists

	std::cout << bum.Size() << std::endl; // output the number of pairs

	bum.Clear(); // clear the container

**Note:** operator `[]` will throw `std::out_of_range exception` if corresponding pair doesn't exist.
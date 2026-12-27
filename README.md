# DSA LeetCode-Problem-Solve-class Solution {
public:
    string intToRoman(int num) {
        static const int values[] = {
            1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1
        };
        static const char* symbols[] = {
            "M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"
        };

        string result;
        result.reserve(15); // Longest numeral in [1, 3999] is 3888 ("MMMDCCCLXXXVIII")

        for (int i = 0; i < 13 && num > 0; ++i) {
            while (num >= values[i]) {
                result += symbols[i];
                num -= values[i];
            }
        }

        return result;
    }
};

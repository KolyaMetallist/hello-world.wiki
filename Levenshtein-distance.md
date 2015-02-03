Computing Levenshtein distance
Recursive

This is a straightforward, but inefficient, recursive pseudocode implementation of a LevenshteinDistance function that takes two strings, s and t, together with their lengths, and returns the Levenshtein distance between them:
    
    // len_s and len_t are the number of characters in string s and t respectively
    int LevenshteinDistance(string s, int len_s, string t, int len_t)
    {
      /* base case: empty strings */
      if (len_s == 0) return len_t;
      if (len_t == 0) return len_s;
     
      /* test if last characters of the strings match */
      if (s[len_s-1] == t[len_t-1])
          cost = 0;
      else
          cost = 1;
     
      /* return minimum of delete char from s, delete char from t, and delete char from both */
      return minimum(LevenshteinDistance(s, len_s - 1, t, len_t    ) + 1,
                     LevenshteinDistance(s, len_s    , t, len_t - 1) + 1,
                     LevenshteinDistance(s, len_s - 1, t, len_t - 1) + cost);
    }
        
Unfortunately, this straightforward recursive implementation is very inefficient because it recomputes the Levenshtein distance of the same substrings many times.

A more efficient method would never repeat the same distance calculation. For example, the Levenshtein distance of all possible prefixes might be stored in an array d[][] where d[i][j] is the distance between the first i characters of string s and the first j characters of string t. The table is easy to construct one row at a time starting with row 0. When the entire table has been built, the desired distance is d[len_s][len_t]. While this technique is significantly faster, it will consume len_s * len_t more memory than the straightforward recursive implementation.
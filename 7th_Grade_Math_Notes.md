math_notes:
  grade_7:
    decimals:
      comparing_decimals:
        steps:
          - Compare whole numbers first.
          - Compare tenths, hundredths, thousandths, etc.
          - Add zeros to match decimal places if needed.
        tips: "Decimal does not change when zeros are added at the end. Always line up decimal points."
        example: "Compare 3.45 and 3.4500 → equal."
      rounding_decimals:
        steps:
          - Identify the place value to round to.
          - Look at the digit to the right.
          - If 5 or more, round up; else stay the same.
          - Remove all digits to the right.
        example: "Round 3.276 to hundredths → 3.28."
      operations:
        addition_subtraction:
          steps:
            - Line up decimal points vertically.
            - Add or subtract as if whole numbers.
            - Bring decimal straight down.
          example: "3.25 + 1.4 = 4.65"
        multiplication:
          steps:
            - Multiply numbers as whole numbers.
            - Count total decimal places from both numbers.
            - Place decimal in answer.
          example: "1.2 × 3.4 → 12 × 34 = 408 → 2 decimal places → 4.08"
        division:
          steps:
            - Make divisor a whole number by moving decimal.
            - Move decimal in dividend the same number of places.
            - Divide as whole numbers.
            - Bring decimal straight up.
          example: "4.8 ÷ 0.6 → 48 ÷ 6 = 8"
    integers:
      addition:
        same_signs: "Add absolute values, keep sign."
        different_signs: "Subtract smaller absolute value from larger; keep larger sign."
        example: "(-3)+(-5)=-8, 7+(-4)=3"
      subtraction:
        steps:
          - Change subtraction to addition.
          - Change sign of second number.
          - Follow addition rules.
        example: "5 - (-3) → 5 + 3 = 8"
      multiplication_division:
        same_signs: "Result positive."
        different_signs: "Result negative."
        example: "(-2)*3=-6, (-4)/(-2)=2"
    ratios_proportions:
      ratio: "Compare two quantities a:b or a/b"
      proportion:
        definition: "Two ratios set equal"
        solving: "Cross multiply: a/b = c/d → a*d = b*c"
        example: "2/3 = x/6 → 2*6=3x → x=4"
      unit_rates: "Compare quantity to 1 unit"
        example: "120 miles / 2 hours → 60 mph"
    percentages:
      find_percentage:
        steps:
          - Convert % to decimal.
          - Multiply by number.
        example: "25% of 80 → 0.25*80 = 20"
      percent_change:
        steps:
          - Subtract original from new (or vice versa)
          - Divide by original
          - Multiply by 100
        example: "$20 → $15 → (20-15)/20*100 = 25% decrease"
    statistics:
      mean_median_mode:
        mean: "Sum ÷ number of data points"
        median: "Middle number (or average of middle two)"
        mode: "Most frequent number(s)"
      stem_leaf_plot:
        steps:
          - Order data.
          - Choose stems (whole numbers), leaves (tenths).
          - Sort data into stems, arrange leaves ascending.
      box_whisker_plot:
        steps:
          - Order data.
          - Find median.
          - Find lower and upper quartiles (exclude median).
          - Identify extremes.
          - Draw box & whiskers on number line.
      probability:
        fraction_decimal_percent:
          steps:
            - Fraction → decimal: numerator ÷ denominator.
            - Decimal → percent: multiply by 100.
            - Percent → decimal: divide by 100.
  grade_8:
    algebra:
      solving_linear_equations:
        steps:
          - Simplify both sides.
          - Combine like terms.
          - Isolate variable.
        example: "2x + 3 = 11 → 2x=8 → x=4"
      inequalities:
        steps:
          - Solve like equations.
          - Flip inequality when multiplying/dividing by negative.
        example: "-2x > 6 → x < -3"
    functions:
      slope:
        formula: "(y2 - y1)/(x2 - x1)"
        example: "Slope of points (2,3) & (4,7) → (7-3)/(4-2)=2"
      graphing_linear:
        steps:
          - Find slope and y-intercept.
          - Plot intercept.
          - Use slope to find another point.
  grade_9:
    geometry:
      pythagorean_theorem: "a² + b² = c²"
        example: "3²+4²=5² → 9+16=25"
      angles_polygons:
        sum_interior: "(n-2)*180"
        sum_exterior: "360"
      transformations:
        types: [translation, rotation, reflection, dilation]
    advanced_algebra:
      factoring:
        methods: [GCF, trinomials, difference_of_squares]
      quadratic_equations:
        methods: [factoring, quadratic_formula, completing_square]
        example: "x²-5x+6=0 → (x-2)(x-3)=0 → x=2,3"
  grade_10:
    trigonometry:
      definitions:
        sin: "opposite/hypotenuse"
        cos: "adjacent/hypotenuse"
        tan: "opposite/adjacent"
      solving_triangles:
        steps:
          - Use SOHCAHTOA.
          - Check triangle rules.
    functions:
      linear_quadratic:
        steps:
          - Identify function type.
          - Find intercepts.
          - Graph.
  grade_11:
    probability_statistics:
      combinations_permutations:
        combinations: "nCr = n!/(r!(n-r)!)"
        permutations: "nPr = n!/(n-r)!"
      probability_rules:
        addition: "P(A or B) = P(A)+P(B)-P(A and B)"
        multiplication: "P(A and B) = P(A)*P(B|A)"
    pre_calculus:
      sequences_series:
        arithmetic: "a_n = a1 + (n-1)d"
        geometric: "a_n = a1 * r^(n-1)"
      limits:
        definition: "Value function approaches as x approaches a number"
        example: "lim x→2 (x²-4)/(x-2) → factor numerator → (x-2)(x+2)/(x-2)=x+2 → 4"
      logarithms:
        definition: "log_b(a) = c means b^c = a"
        example: "log_2(8)=3 because 2³=8"
      functions:
        inverse_functions:
          steps:
            - Replace f(x) with y
            - Swap x and y
            - Solve for y
        example: "f(x)=2x+3 → y=2x+3 → x=2y+3 → y=(x-3)/2"

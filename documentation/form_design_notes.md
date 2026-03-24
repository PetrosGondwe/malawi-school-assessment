# Form Design Notes

## Why This Form Was Built

This form helps NGOs and the Ministry of Education collect school data quickly and accurately. Instead of paper forms that take weeks to process, this digital form gives instant results.

## Section Breakdown

### Section 1: School Identification
- **Division dropdown:** 5 education divisions in Malawi
- **School dropdown:** Uses external CSV file with 6,500+ schools
- **GPS:** Confirms enumerator visited the school
- **Photo:** Visual evidence of school entrance

### Section 2: Enrollment
- Boys and girls counted separately
- Auto-calculates total students
- Detailed by standard for planning

### Section 3: Infrastructure
- Counts total classrooms
- Asks how many are good, fair, poor
- Repeat group for per-classroom details

### Section 4: WASH (Water, Sanitation, Hygiene)
- Water source type and functionality
- Latrine counts (boys, girls, staff)
- Girls' latrine locks (important for keeping girls in school)
- Menstrual hygiene facilities

### Section 5: Teaching Materials
- Repeat group for each subject
- Tracks textbooks, teacher guides, chalkboards

### Section 6: Teacher Information
- Total teachers by gender
- Certified vs. volunteer teachers
- Repeat group for individual teacher details

### Section 7: Key Indicators (Auto-Calculated)
All these calculate automatically while enumerator fills the form:
- Student-Teacher Ratio
- Student-Latrine Ratio
- Overcrowding Index
- Infrastructure Score
- Teacher Shortage Indicator
- WASH Score
- Viability Score

### Section 8: Summary
- Enumerator flags urgent intervention needs
- Lists priority issues
- Recommendations

## National Standards Used

| Standard | Value | Source |
|----------|-------|--------|
| Student-Teacher Ratio | 40:1 | Malawi Ministry of Education |
| Student-Latrine Ratio | 40:1 | Malawi Ministry of Education |
| Students per Classroom | 50 | Malawi Ministry of Education |
| WASH Score Target | 60% | UNICEF Malawi |

## Mobile Optimizations

- `search` appearance for school dropdown (handles 6,500+ schools)
- `field-list` for repeat groups (compact on mobile)
- `max-pixels: 1024` for photos (80% smaller files)
- `numbers` appearance for numeric fields (shows number keyboard)
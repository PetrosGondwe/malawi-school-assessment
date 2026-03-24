# Testing Report

## Test Environment

| Item | Details |
|------|---------|
| Platform | Kobo Toolbox (kf.kobotoolbox.org) |
| Mobile App | Kobocollect v1.31.0 |
| Testing Date | March 2026 |
| Tester | [Your Name] |

## Test Results

### Test 1: Form Upload
| What I Did | What Happened | Result |
|------------|---------------|--------|
| Uploaded XLSForm to Kobo | Form processed successfully | ✅ Pass |
| Checked for errors | No validation errors | ✅ Pass |

### Test 2: Cascading Selects
| What I Did | What Happened | Result |
|------------|---------------|--------|
| Selected "South East" division | School dropdown showed only south_east schools | ✅ Pass |
| Selected "North" division | School dropdown showed only north schools | ✅ Pass |
| Typed "Zomba" in search | Filtered to schools with "Zomba" | ✅ Pass |

### Test 3: Calculations
| Test Data | Expected Result | Actual Result |
|-----------|-----------------|---------------|
| Boys: 200, Girls: 180 | Total Students: 380 | 380 ✅ |
| Teachers: 10, Students: 500 | Student-Teacher Ratio: 50:1 | 50:1 ✅ |
| Good Classrooms: 5, Total: 10 | Infrastructure Score: 50% | 50% ✅ |
| Water functional: Yes, Latrine ratio: 35:1, Locks: Yes, MH: Yes | WASH Score: 100 | 100 ✅ |

### Test 4: Alerts
| Condition | Expected Alert | Actual Result |
|-----------|----------------|---------------|
| Student-Latrine Ratio: 60:1 | WASH Alert appears | ✅ Appeared |
| Overcrowding Index: 65 | Overcrowding Alert appears | ✅ Appeared |
| Student-Teacher Ratio: 55:1 | Teacher Shortage Alert appears | ✅ Appeared |

### Test 5: Mobile Testing (Kobocollect)
| Test | Result |
|------|--------|
| Form downloaded successfully | ✅ Pass |
| All questions appear correctly | ✅ Pass |
| GPS captures location | ✅ Pass |
| Photos taken and saved | ✅ Pass |
| Form saves offline | ✅ Pass |
| Form submits when online | ✅ Pass |

### Test 6: Repeat Groups
| Test | Result |
|------|--------|
| Added 5 classrooms | ✅ All saved |
| Added 10 teachers | ✅ All saved |
| Added 8 subjects | ✅ All saved |

### Test 7: Data Export
| Test | Result |
|------|--------|
| Exported to Excel | ✅ Opens correctly |
| Exported to CSV | ✅ Opens correctly |
| Exported to SPSS | ✅ Compatible |

## Issues Found and Fixed

| Issue | Fix Applied |
|-------|-------------|
| School dropdown empty | Added `.csv` to file reference |
| Resource adequacy calculation error | Removed unsupported `avg()` function |
| Viability score formula | Simplified to weighted average |
| Alert notes showing both languages | Split into separate columns |

## Conclusion

All critical features work as expected. Form is ready for deployment.
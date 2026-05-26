# Security Code Review Report

**Project:** java-sec-code (Security Vulnerability Demonstration Project)
**Review Date:** 2025-12-19
**Reviewer:** Qoder Security Review

---

## Executive Summary

Two changes were reviewed in the java-sec-code repository, a project intentionally designed to demonstrate common Java security vulnerabilities. The changes have **conflicting security implications** - one change is beneficial, while the other **breaks the vulnerability demonstration functionality**.

**Overall Assessment: MIXED - Requires corrective action**

---

## Change 1: pom.xml - Fastjson Version Upgrade (1.2.24 → 1.2.83)

### Change Details
- **File:** `/Users/zd/01-Code/github/java-sec-code/pom.xml`, Line 49
- **Change:** `<version>1.2.24</version>` → `<version>1.2.83</version>`

### Security Impact Analysis

**Impact: POSITIVE (Security Improvement)**

1. **Vulnerability Mitigation:** Fastjson 1.2.24 contains multiple critical remote code execution (RCE) vulnerabilities:
   - Auto-type deserialization vulnerabilities (CVE-2017-18349 and related)
   - The version 1.2.24 is notorious for being easily exploitable
   
2. **Version 1.2.83 Improvements:**
   - Added comprehensive blacklist for dangerous classes
   - Improved SafeMode mechanism
   - Fixed numerous auto-type bypass vulnerabilities discovered between 1.2.24 and 1.2.83

### Appropriateness for Project Purpose

**CONCERN: May break vulnerability demonstration**

The file `src/main/java/org/joychou/controller/Fastjson.java` contains:
- Line 23: `JSONObject ob = JSON.parseObject(params);` - Direct deserialization of user input
- Line 32-33: Contains an actual exploit payload for Fastjson RCE

**Potential Issue:** Fastjson 1.2.83's enhanced security measures may block the demonstration exploit payload shown in line 32-33, preventing the vulnerability from being demonstrated effectively.

### Recommendations

1. **If the goal is to demonstrate the vulnerability:** 
   - Consider keeping 1.2.24 in a dedicated "vulnerable" profile
   - OR use version 1.2.68-1.2.80 which still have exploitable vulnerabilities but are more realistic targets
   
2. **If the goal is to demonstrate secure coding:**
   - The upgrade to 1.2.83 is appropriate
   - Consider adding comments explaining why the upgrade was made

3. **Best Practice:** Add both vulnerable and secure versions with Maven profiles to demonstrate both scenarios

---

## Change 2: UserMapper.java - SQL Injection Fix

### Change Details
- **File:** `/Users/zd/01-Code/github/java-sec-code/src/main/java/org/joychou/mapper/UserMapper.java`, Line 20
- **Change:** `${username}` → `#{username}` in `findByUserNameVuln01` method

### Security Impact Analysis

**Impact: NEGATIVE for this project's purpose (Breaks Demo)**

1. **Technical Change:**
   - `${username}` - String substitution (VULNERABLE to SQL injection)
   - `#{username}` - Prepared statement parameter (SAFE from SQL injection)

2. **Critical Issue:** The method is named `findByUserNameVuln01`, clearly indicating it's intended to be a vulnerable example.

3. **Demonstration Impact:** 
   - The endpoint `/sqli/mybatis/vuln01` (SQLI.java, Line 140-142) calls this method
   - The comment on Line 134-135 shows the intended exploit: `username=joychou' or '1'='1`
   - **This exploit will NO LONGER WORK after this change**

### Code Quality Analysis

**The change itself follows security best practices BUT is inappropriate for this context:**

- Using `#{}` is the correct approach in production code
- However, this is a demonstration project where the vulnerability needs to work
- The change makes the "vuln01" endpoint no longer vulnerable, defeating its purpose

### Comparison with Other Vulnerable Methods

The codebase has consistent patterns for vulnerable demonstrations:
- `findByUserNameVuln02` (Line 16-18 in UserMapper.xml): Uses `${_parameter}` - **Still vulnerable**
- `findByUserNameVuln03` (Line 20-25 in UserMapper.xml): Uses `${order}` - **Still vulnerable**

These remain properly vulnerable, suggesting the change to `Vuln01` may have been unintentional.

### Recommendations

**IMMEDIATE ACTION REQUIRED:**

1. **Revert this change** to restore vulnerability demonstration:
   ```java
   @Select("select * from users where username = '${username}'")
   List<User> findByUserNameVuln01(@Param("username") String username);
   ```

2. **If both vulnerable and secure versions are needed:**
   - Keep `findByUserNameVuln01` as vulnerable (use `${}`)
   - The secure version already exists as `findByUserName` method (Line 17-18)

3. **Add documentation comments** to clarify intent:
   ```java
   /**
    * VULNERABLE EXAMPLE - SQL Injection via MyBatis ${} string substitution
    * DO NOT use this pattern in production code!
    * Exploit: /sqli/mybatis/vuln01?username=joychou' or '1'='1
    */
   ```

---

## Overall Assessment

| Change | Security Impact | Demo Functionality | Recommendation |
|--------|----------------|-------------------|----------------|
| Fastjson 1.2.24 → 1.2.83 | Improved | Potentially Broken | Needs review/testing |
| `${username}` → `#{username}` | Improved | **BROKEN** | **REVERT** |

### Critical Issues

1. **Change 2 breaks the primary purpose** of the `vuln01` endpoint - it's no longer vulnerable
2. **Change 1 may break** the Fastjson exploit demonstration (needs testing)

### Positive Observations

- Both changes demonstrate good security practices for production code
- The project maintains other working vulnerable examples (Vuln02, Vuln03)
- The secure version (`findByUserName`) already exists, making the fix to Vuln01 redundant

### Final Recommendations

1. **Revert Change 2** immediately - `findByUserNameVuln01` must use `${username}` to demonstrate SQL injection
2. **Test Change 1** to verify the Fastjson exploit still works with version 1.2.83
3. **Consider adding Maven profiles** to switch between vulnerable and secure dependency versions
4. **Add clear documentation** distinguishing vulnerable examples from secure examples
5. **Add WARNING comments** in vulnerable code to prevent accidental "fixes"

---

## Files Reviewed

- `/Users/zd/01-Code/github/java-sec-code/pom.xml`
- `/Users/zd/01-Code/github/java-sec-code/src/main/java/org/joychou/mapper/UserMapper.java`
- `/Users/zd/01-Code/github/java-sec-code/src/main/java/org/joychou/controller/SQLI.java`
- `/Users/zd/01-Code/github/java-sec-code/src/main/resources/mapper/UserMapper.xml`
- `/Users/zd/01-Code/github/java-sec-code/src/main/java/org/joychou/controller/Fastjson.java`

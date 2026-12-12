
# SharafAI - Session 1
## Prompt Engineering Assignments

**Course:** SharafAI AI Track  
**Session:** Week 01

---

# Part 1: Lab Exercises

## Exercise 3: UI/UX Specifications

### 1. Weak Prompt
Design a sign-up screen.

### 2. Weak Response
It's a 390×844 phone screen with a warm off-white background and a deep green accent. It has a “Create your account” headline, name, email and password fields with a hint, a primary “Create account” button, Google and Apple options, and a log-in link with terms at the bottom. I assumed a generic app with no brand, so the colors and copy are placeholders. I also tightened the spacing after my layout check showed the first version would run past the bottom edge.
### Screenshot
<img src="weak-prompt-ui.png" alt="Weak Prompt Result" width="200">

### 3. Improved Prompt (T-C-R-E-I)
T — Task
Act as a professional UI/UX designer and product specification writer.
Create a detailed and structured UI specification for a mobile sign-up screen.

C — Context
The screen belongs to a mobile learning application designed for university students.
The application uses Arabic as its primary language, follows a Right-to-Left (RTL) layout, and includes English technical terms where appropriate.
The target users are university students who need a simple, clear, and accessible registration experience.

R — References and Requirements
The sign-up screen must include the following four input fields:
Full Name
University Email
Password
Major
Include the following requirements in the specification:
Components: Identify all UI components, including input fields, labels, buttons, and navigation elements.
Field Validations: Define validation rules for each input field.
Error Messages: Provide clear and helpful error messages in Arabic for invalid or missing inputs.
Screen States: Describe Empty, Loading, and Error states, including how the interface behaves in each state.
Accessibility Notes: Include accessibility recommendations such as readable text, sufficient contrast, clear labels, and screen reader support.
RTL Layout Rules: Explain how the interface should be arranged for Arabic users, including text alignment, input direction, icons, and button placement.
Do not omit any of the four required input fields. If a validation rule or university-specific detail is not provided, clearly identify it as a recommendation or configurable assumption rather than inventing a fixed requirement.

E — Evaluate
Before presenting the final result, evaluate the specification against all the requirements above.
Check that:
All four input fields are included.
Each field has appropriate validation rules.
Arabic error messages are provided.
Empty, Loading, and Error states are covered.
Accessibility requirements are addressed.
RTL layout rules are clearly explained.
Identify any missing or incomplete requirements.

I — Iterate
Revise and improve the specification to address any missing or incomplete requirements.
Ensure that the final result is complete, consistent, practical, and ready for implementation by a development team.

Output Format
Present the final UI specification as a well-organized Markdown table.
Use the following columns:
| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
Write user-facing labels and error messages in Arabic, while keeping technical terms in English.

### 4. Improved Response

# Mobile Sign-Up Screen – UI/UX Specification

**Application Type:** Mobile Learning Application  
**Target Users:** University Students  
**Primary Language:** Arabic  
**Layout Direction:** Right-to-Left (RTL)  
**Platform:** Mobile (iOS and Android)

## 1. UI Components and Functional Specifications

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| Header | Page Title | Display the title "إنشاء حساب جديد" at the top of the screen, using a clear and readable font. | Must be visible when the screen loads. | — |
| Header | Subtitle | Display a short description: "أنشئ حسابك وابدأ رحلتك التعليمية معنا." | Provides context and encourages users to register. | — |
| Navigation | Back Button | Display a back arrow in the top-right corner, following the RTL layout. | Navigates to the previous screen when pressed. | — |
| Input Field | Full Name Label | Display the label "الاسم الكامل" above the input field. | Must be clearly associated with the input field. | — |
| Input Field | Full Name Input | Provide a text input field with the placeholder "أدخل اسمك الكامل". | Required field. Accept Arabic and English letters and spaces. Reject numbers and unsupported special characters. Minimum and maximum length should be configurable; recommended minimum is 3 characters. | "يرجى إدخال الاسم الكامل." / "يرجى إدخال اسم صحيح." |
| Input Field | University Email Label | Display the label "البريد الإلكتروني الجامعي" above the input field. | Must clearly identify the required university email. | — |
| Input Field | University Email Input | Provide an email input field with the placeholder "أدخل بريدك الإلكتروني الجامعي". | Required field. Validate email format using standard email validation. University email domain must be configurable according to the institution's policy. | "يرجى إدخال البريد الإلكتروني الجامعي." / "يرجى إدخال بريد إلكتروني صحيح." / "يرجى استخدام البريد الإلكتروني الجامعي المعتمد." |
| Input Field | Password Label | Display the label "كلمة المرور" above the input field. | Must be clearly associated with the password input. | — |
| Input Field | Password Input | Provide a secure password field with the placeholder "أدخل كلمة المرور". Include a Show/Hide Password icon. | Required field. Recommended minimum length is 8 characters. Additional complexity rules, if required, should be configurable according to the application's security policy. | "يرجى إدخال كلمة المرور." / "يجب ألا تقل كلمة المرور عن 8 أحرف." |
| Input Field | Major Label | Display the label "التخصص الجامعي" above the input field. | Must clearly identify the student's academic major. | — |
| Input Field | Major Selection | Provide a searchable dropdown with the placeholder "اختر تخصصك الجامعي". Display available majors in Arabic where possible. | Required field. The student must select a valid major from the available list. The list should be configurable by the university. | "يرجى اختيار التخصص الجامعي." / "التخصص المحدد غير متاح." |
| Input Interaction | Input Focus | Highlight the currently selected input field with a visible border or focus indicator. | Only one field should appear focused at a time. | — |
| Input Interaction | Input Icons | Use appropriate icons where helpful, such as an email icon, password visibility icon, and dropdown arrow. | Icons must not replace text labels. Their direction and placement must respect RTL rules. | — |
| Validation | Required Fields | All four fields must be completed before successful registration. | Validate missing fields when the user submits the form. Display errors next to the relevant fields. | "يرجى تعبئة جميع الحقول المطلوبة." |
| Validation | Real-Time Validation | Validate input while typing or when the user leaves a field (onBlur). | Avoid displaying errors before the user has interacted with a field. | Display the corresponding field-specific error message. |
| Primary Action | Sign-Up Button | Display a prominent button labeled "إنشاء حساب" at the bottom of the form. | When pressed, validate all fields and submit valid information to the registration service. | "يرجى تصحيح الأخطاء قبل المتابعة." |
| Secondary Action | Login Link | Display the text "لديك حساب بالفعل؟ تسجيل الدخول" below the primary button. | Navigate to the Login screen when pressed. | — |
| Feedback | Success Message | Display a success message after successful account creation. | Navigate to the next appropriate screen, such as email verification, if required by the application's authentication flow. | — |

## 2. Screen States

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| Empty State | Initial Screen | Display all four empty input fields with their labels and placeholders. The Sign-Up button should be visible. | No errors should appear when the screen first opens. Submitting an empty form should trigger validation. | "يرجى تعبئة جميع الحقول المطلوبة." |
| Loading State | Loading Indicator | Display a loading spinner inside the Sign-Up button or next to it. | Appears when registration data is being submitted. Prevent repeated submissions and temporarily disable the button. | — |
| Loading State | Input Fields | Keep the entered information visible while the request is processing. | Prevent unintended changes during submission, where appropriate. | — |
| Error State | Field Validation Error | Highlight invalid fields using an error border and display the relevant message below each field. | The user can correct the input and resubmit the form. | Display the corresponding Arabic validation message. |
| Error State | Network Error | Display a clear message if the registration request fails because of a network connection problem. | Preserve all entered information and allow the user to retry. | "تعذر الاتصال بالإنترنت. يرجى التحقق من الاتصال والمحاولة مرة أخرى." |
| Error State | Server Error | Display a general error message if the server cannot process the registration request. | Keep the user's entered information and provide a retry option. | "حدث خطأ أثناء إنشاء الحساب. يرجى المحاولة مرة أخرى لاحقاً." |
| Error State | Email Already Registered | Inform the user if the email address is already associated with an existing account. | Allow the user to return to the email field or navigate to Login. | "هذا البريد الإلكتروني مسجل مسبقاً. يمكنك تسجيل الدخول بدلاً من ذلك." |

## 3. Accessibility Requirements

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| Accessibility | Typography | Use readable Arabic fonts and appropriate font sizes. Recommended minimum body text size is 16sp. | Ensure text remains readable on different screen sizes. | — |
| Accessibility | Color Contrast | Maintain sufficient contrast between text, backgrounds, input borders, and buttons. Follow WCAG 2.2 AA contrast recommendations. | Normal text should have a contrast ratio of at least 4.5:1. | — |
| Accessibility | Input Labels | Provide a persistent visible label for every input field. Do not rely only on placeholders. | Screen readers should identify each field using its accessible label. | — |
| Accessibility | Screen Reader Support | Provide meaningful accessibility labels and descriptions for buttons, input fields, and interactive icons. | Support VoiceOver on iOS and TalkBack on Android. | — |
| Accessibility | Error Identification | Display validation errors using both text and visual indicators, not color alone. | Associate each error message with its corresponding input field using accessible descriptions. | Use clear Arabic error messages. |
| Accessibility | Touch Targets | Ensure buttons, icons, and interactive elements have sufficiently large touch areas. | Recommended minimum touch target is 44 × 44 pt on iOS and 48 × 48 dp on Android. | — |
| Accessibility | Keyboard Navigation | Support logical navigation between fields and interactive elements. | The keyboard's Next action should move to the next field, and Done should dismiss the keyboard or submit where appropriate. | — |
| Accessibility | Password Visibility | Provide an accessible Show/Hide Password control. | Screen readers should announce the control's current state. | — |

## 4. RTL Layout Rules

| Category | Component / Element | Specification | Validation / Behavior | Arabic Error Message |
|---|---|---|---|---|
| RTL Layout | Screen Direction | Use Right-to-Left (RTL) as the default layout direction for the entire screen. | Components should follow Arabic reading and navigation order. | — |
| RTL Layout | Text Alignment | Align Arabic titles, labels, descriptions, and error messages to the right. | Maintain consistent alignment throughout the screen. | — |
| RTL Layout | Input Fields | Position labels and input text according to the field's content direction. Arabic text should be RTL, while email addresses and passwords should use LTR input direction. | Prevent incorrect cursor positioning and text rendering. | — |
| RTL Layout | Navigation Icons | Position the back button in the top-right corner and ensure its arrow points in the appropriate navigation direction. | Use direction-aware icons rather than simply mirroring every icon. | — |
| RTL Layout | Input Icons | Place decorative or leading icons consistently according to RTL conventions. Keep password visibility and dropdown controls easy to locate. | Icons must not overlap input text or interfere with text entry. | — |
| RTL Layout | Buttons | Make the primary Sign-Up button full-width or visually prominent, with its label centered. | Maintain consistent positioning and spacing. | — |
| RTL Layout | Form Order | Arrange fields vertically in this order: Full Name, University Email, Password, Major. | Preserve a logical top-to-bottom registration flow. | — |
| RTL Layout | Mixed-Language Content | Ensure English technical content, email addresses, and passwords are displayed correctly inside the Arabic interface. | Use appropriate text direction for mixed Arabic and English content to avoid visual ordering issues. | — |
| RTL Layout | Spacing and Margins | Maintain consistent padding and spacing between fields, labels, and buttons. | Recommended horizontal screen padding is 16–24 dp. | — |

## 5. Final Evaluation Checklist

The specification was reviewed against all the requested requirements and improved to ensure implementation completeness.

| Evaluation Requirement | Expected Result | Final Status |
|---|---|---|
| Full Name field | Included with validation rules and Arabic error messages. | Complete |
| University Email field | Included with email format validation and configurable university domain. | Complete |
| Password field | Included with minimum length recommendation and visibility control. | Complete |
| Major field | Included with searchable dropdown and configurable university majors. | Complete |
| UI Components | Labels, inputs, buttons, icons, and navigation elements are specified. | Complete |
| Field Validations | Each required field has appropriate validation rules. | Complete |
| Arabic Error Messages | Clear Arabic messages are provided for missing and invalid inputs. | Complete |
| Empty State | Initial screen behavior and empty form validation are described. | Complete |
| Loading State | Loading indicator, disabled submission, and input behavior are specified. | Complete |
| Error State | Field, network, server, and duplicate email errors are covered. | Complete |
| Accessibility | Typography, contrast, screen readers, touch targets, and keyboard navigation are addressed. | Complete |
| RTL Layout | Text alignment, input direction, icons, buttons, and form order are explained. | Complete |
| Configurable Assumptions | University email domains, available majors, and password complexity policies are identified as configurable. | Complete |

**Final Assessment:** The specification covers all requested requirements and is ready to serve as an implementation reference for the UI/UX design and mobile development teams.

**Implementation Note:** The university's approved email domains, available academic majors, and final password security policy must be confirmed before development. The recommended values in this document should not be treated as fixed university requirements.

### Screenshot 
<img src="improved-prompt-ui.png" alt="Improved Prompt Result" width="200">

### 5. Evaluation and Iteration
بعد الحصول على نتيجة البرومبت المحسّن، قمت بمراجعة المخرجات والتأكد من أنها تغطي المتطلبات التي حددتها في البرومبت.

لاحظت أن النتيجة كانت أكثر تفصيلاً وتنظيماً من النتيجة السابقة، حيث تم تقسيم مواصفات واجهة التسجيل إلى عدة جداول تشمل عناصر الواجهة، وقواعد التحقق من الحقول، ورسائل الخطأ، وحالات الشاشة، ومتطلبات إمكانية الوصول، وقواعد تصميم RTL.

كما تمت مراجعة قائمة التقييم النهائية (Final Evaluation Checklist)، والتي ساعدت على التأكد من وجود جميع العناصر المطلوبة وعدم إغفال أي منها.

خلال العمل واجهت مشكلة في تنسيق الجداول عند نسخها إلى GitHub، حيث ظهرت بعض المعلومات كنص متواصل بدلاً من جداول منظمة. لذلك طلبت من الذكاء الاصطناعي إعادة تنسيق الإجابة باستخدام صيغة Markdown الصحيحة، وبعد ذلك أصبحت الجداول تظهر بشكل صحيح.

وفي النهاية، احتفظت أيضاً بصورة التصميم المرئي الناتج عن البرومبت المحسّن لإظهار شكل واجهة التسجيل المقترحة.

### 6. Comparison and Analysis
من خلال التجربتين، لاحظت وجود فرق واضح بين النتيجة التي حصلت عليها باستخدام البرومبت الضعيف والنتيجة التي حصلت عليها باستخدام البرومبت المحسّن.

في التجربة الأولى، استخدمت أمراً بسيطاً جداً وهو "Design a sign-up screen"، وكانت النتيجة عبارة عن تصميم مرئي لواجهة تسجيل حساب مع وصف مختصر لبعض عناصرها. لكن النتيجة لم تتضمن جميع التفاصيل المطلوبة، مثل قواعد التحقق من الحقول، ورسائل الخطأ، وحالات الشاشة، ومتطلبات إمكانية الوصول، وقواعد تصميم RTL.

أما في التجربة الثانية، فقد استخدمت إطار T-C-R-E-I لكتابة برومبت أكثر وضوحاً وتفصيلاً، حيث حددت دور الذكاء الاصطناعي، وسياق التطبيق، والمتطلبات المطلوبة، بالإضافة إلى طلب مراجعة النتيجة وتحسينها.

نتيجة لذلك، حصلت على مواصفات أكثر شمولاً وتنظيماً، وتم عرض المعلومات ضمن جداول Markdown، مع تغطية العناصر المطلوبة وإضافة قائمة تقييم نهائية للتأكد من اكتمال المواصفات.

من خلال هذه المقارنة، استنتجت أن جودة إجابة الذكاء الاصطناعي تعتمد بشكل كبير على طريقة صياغة البرومبت ووضوح التعليمات المقدمة له. فكلما كانت المهمة والمتطلبات أكثر تحديداً، كانت النتيجة أقرب إلى الهدف المطلوب وأكثر فائدة في العمل.

------

## Exercise 4: Algorithm Efficiency - Two Sum

### 1. Weak Prompt
سرع هالكود

### 2. Weak Response
  ```python
def two_sum(nums: list[int], target: int) -> list[int] | None:
    seen: dict[int, int] = {}

    for idx, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], idx]
        seen[num] = idx

    return None


print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

### 3. Improved Prompt (T-C-R-E-I)
T — Task
Act as a professional Python developer and algorithm optimization expert.
Improve the given Two Sum Python code by optimizing its time complexity from O(N²) to O(N).

C — Context
The code solves the Two Sum problem, where the goal is to find two different indices in a list of integers such that the values at those indices add up to a given target.
The solution should be efficient, easy to understand, and compatible with Python.

R — References and Requirements
Use a Python dictionary (dict) as a Hash Map to store previously visited numbers and their indices.
Solve the problem using a single pass through the list.
Do not use nested loops.
Handle the following edge cases:
Empty input list.
No valid solution.
Negative numbers.
Duplicate numbers.
Using the same number twice is allowed only if it appears at two different indices.
Do not use external libraries.

E — Evaluate
Make sure that:
The time complexity is O(N).
The space complexity is O(N).
The solution correctly handles all the edge cases.
The code is readable and easy to understand.

I — Iterate
If the solution does not meet all the requirements, review it and improve it until it satisfies them.
Expected Output:
The complete optimized Python code.
A table comparing the time and space complexity before and after optimization.
At least five test cases using assert statements to verify the solution, including the edge cases.
Here is the original code:
 ```python
def two_sum(nums, target):
    for i in range(len(nums)):
        for j in range(i + 1, len(nums)):
            if nums[i] + nums[j] == target:
                return [i, j]
    return None

print(two_sum([2, 7, 11, 15], 9))  # [0, 1]
```

### 4. Improved Response
```python
from typing import List, Optional

def two_sum(nums: List[int], target: int) -> Optional[List[int]]:
    """Return two distinct indices whose values sum to target in O(N) time."""
    seen: dict[int, int] = {}

    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i

    return None

if __name__ == "__main__":
    # Standard case
    assert two_sum([2, 7, 11, 15], 9) == [0, 1]

    # Empty input list
    assert two_sum([], 9) is None

    # No valid solution
    assert two_sum([1, 2, 3], 10) is None

    # Negative numbers
    assert two_sum([-3, 4, 3, 90], 0) == [0, 2]
    assert two_sum([-10, -2, -5, 1], -7) == [1, 2]

    # Duplicate numbers (valid pair at two distinct indices)
    assert two_sum([3, 3], 6) == [0, 1]
    assert two_sum([4, 2, 4, 7], 8) == [0, 2]

    # Same value appears once (cannot use the same index twice)
    assert two_sum([3, 2, 4], 6) == [1, 2]

    print("All assertions passed.")
```

Metric | Before Optimization (Nested Loops) | After Optimization (Single-Pass Hash Map) | Notes |
---|---|---|---|
Time Complexity | O(N²) | O(N) | Each element is visited once; average dictionary lookup and insert are O(1). |
Space Complexity | O(1) | O(N) | Up to N elements may be stored in `seen` before finding a match or exhausting the list. |

### Edge Cases Covered
* **Empty list (`[]`):** `enumerate([])` runs zero iterations and returns `None` safely.
* **No valid solution:** Completes the scan without finding `target - num` in `seen` and returns `None`.
* **Negative numbers:** Subtraction (`target - num`) and dictionary keys work identically with negative integers and zero.
* **Duplicate numbers:** Checking `complement in seen` before `seen[num] = i` matches an earlier occurrence at a smaller index (`[0, 1]` for `[3, 3]`, target `6`). If `[3, 2, 4]` has target `6`, index `0` (`3`) is stored in `seen`, `6 - 3 = 3` is not matched against itself, and `[1, 2]` is returned.
  
### 5. Evaluation and Iteration


قدّم الأمر المحسّن نتيجة جيدة ومتكاملة، حيث استخدم الكود قاموس Dictionary لتحسين أداء الخوارزمية، واستبدل الحلقتين المتداخلتين بحلقة واحدة، مما خفّض التعقيد الزمني من O(N²) إلى O(N).

كما تضمّن الرد جدولاً لمقارنة التعقيد واختبارات assert للتحقق من الحالات الخاصة، مثل القائمة الفارغة والأرقام السالبة والأرقام المكررة وعدم وجود حل.

كانت النتيجة مطابقة للمتطلبات، ولم تكن هناك حاجة إلى تعديلات أساسية.

### 6. Comparison and Analysis
كان الأمر الضعيف عاماً وغير محدد، لذلك لم يوضّح بشكل كافٍ طريقة التحسين أو النتيجة المطلوبة.

أما الأمر المحسّن، فقد حدّد المطلوب بوضوح باستخدام إطار T-C-R-E-I، ووضّح طريقة التحسين والحالات الخاصة وشكل الإجابة المتوقعة.
| وجه المقارنة | الأمر الضعيف | الأمر المحسّن |
| --- | --- | --- |
| التعليمات | عامة | واضحة ومفصلة |
| هدف التحسين | غير محدد | الوصول إلى O(N) |
| طريقة الحل | غير محددة | استخدام Dictionary |
| الحالات الخاصة | غير مذكورة | محددة بوضوح |
| شكل الإجابة | غير محدد | كود وجدول واختبارات |

----------------------------------------------------------------------------------------------------

# Part 2: Weekly Assignment
## 1. شرح المشكلة (Problem Description)

لدينا ملف نصي كبير يحتوي على حوالي 1,000,000 رابط URL. تتمثل المهمة في تطوير برنامج باستخدام Python لمعالجة هذه الروابط واستخراج أسماء النطاقات (Domains) الفريدة منها.

يجب على البرنامج حساب عدد مرات ظهور كل نطاق في الملف، ثم عرض النتائج مرتبة ترتيباً تنازلياً، بدءاً من النطاق الأكثر تكراراً وصولاً إلى الأقل تكراراً.

ينبغي أن يكون الحل بأعلى كفاءة ممكنة من حيث الوقت واستهلاك الذاكرة. ونظراً إلى الحجم الكبير للملف، يجب معالجة البيانات سطراً بسطر (Line by Line) بدلاً من تحميل الملف كاملاً إلى الذاكرة.

كما يجب أن يكون البرنامج قادراً على التعامل مع أشكال مختلفة من الروابط، بما في ذلك روابط `http` و`https`، ووجود البادئتين `www.` و`m.`، مع الاحتفاظ بالنطاقات الفرعية الأخرى (Subdomains)، بالإضافة إلى تجاهل الروابط غير الصالحة والأسطر الفارغة.

## 2. البرومبت (Prompt)

أنت مبرمج Python محترف ومتخصص في تحسين أداء الخوارزميات ومعالجة البيانات الكبيرة.

أريد منك كتابة برنامج Python يقوم باستخراج أسماء النطاقات (Domains) من ملف نصي يحتوي على حوالي 1,000,000 رابط URL، ثم حساب عدد مرات ظهور كل نطاق وترتيب النتائج من الأكثر تكراراً إلى الأقل.

### المتطلبات:

1. اقرأ الملف سطراً بسطر (Line by Line)، ولا تحمّل الملف كاملاً إلى الذاكرة.
2. استخدم مكتبة `urllib.parse` لتحليل الروابط واستخراج أسماء النطاقات.
3. استخدم `collections.Counter` لحساب تكرار النطاقات.
4. وحّد أسماء النطاقات بإزالة البادئتين `www.` و`m.` فقط، مع الاحتفاظ بالنطاقات الفرعية الأخرى مثل `docs.python.org`.
5. تعامل مع اختلاف بروتوكولات الروابط مثل `http` و`https`، وكذلك الروابط التي لا تحتوي على بروتوكول.
6. تجاهل الأسطر الفارغة والروابط غير الصالحة دون إيقاف البرنامج.
7. رتّب النتائج تنازلياً حسب عدد مرات التكرار.
8. اجعل الحل فعالاً من حيث الوقت والذاكرة.

### المطلوب في الإجابة:

- تقديم كود Python كامل وقابل للتنفيذ.
- شرح مختصر لطريقة عمل الكود.
- توضيح التعقيد الزمني (Time Complexity) والتعقيد المكاني (Space Complexity).
- توضيح كيفية تشغيل البرنامج باستخدام اسم ملف الروابط كمدخل.
- التأكد من أن الكود يتعامل مع الحالات الخاصة المذكورة أعلاه.

## 3. الكود الناتج (Generated Code)

تم توليد الكود التالي باستخدام الذكاء الاصطناعي، ثم مراجعته وتصحيح تنسيقه للتأكد من قابليته للتنفيذ وتوافقه مع متطلبات المهمة.

```python
from __future__ import annotations

import argparse
from collections import Counter
from pathlib import Path
from urllib.parse import urlparse


def normalize_domain(raw_url: str) -> str | None:
    """
    Extracts and normalizes the domain from a URL.
    Removes www. and m. prefixes only.
    Returns None for empty or invalid URLs.
    """

    url = raw_url.strip()

    if not url:
        return None

    # Add a default scheme if the URL has no scheme.
    if url.startswith("//"):
        url = f"http:{url}"
    elif "://" not in url:
        url = f"http://{url}"

    try:
        parsed = urlparse(url)

        # Accept only HTTP and HTTPS URLs.
        if parsed.scheme not in {"http", "https"}:
            return None

        host = parsed.hostname

        if not host:
            return None

        # Validate the port if one is present.
        _ = parsed.port

    except ValueError:
        return None

    domain = host.lower().rstrip(".")

    # Remove www. and m. prefixes while preserving other subdomains.
    while domain.startswith(("www.", "m.")):
        domain = domain.split(".", 1)[1]

    # Basic validation of domain labels.
    labels = domain.split(".")

    if len(labels) < 2:
        return None

    for label in labels:
        if (
            not label
            or len(label) > 63
            or label.startswith("-")
            or label.endswith("-")
            or not all(char.isalnum() or char == "-" for char in label)
        ):
            return None

    return domain


def count_domains(file_path: Path) -> Counter[str]:
    """Read the file line by line and count domain occurrences."""

    counts: Counter[str] = Counter()

    with file_path.open(
        "r",
        encoding="utf-8",
        errors="replace"
    ) as file:

        for line in file:
            domain = normalize_domain(line)

            if domain is not None:
                counts[domain] += 1

    return counts


def main() -> None:
    parser = argparse.ArgumentParser(
        description="Extract domains from a URL file and sort them by frequency."
    )

    parser.add_argument(
        "input_file",
        type=Path,
        help="Path to the text file containing URLs."
    )

    parser.add_argument(
        "-n",
        "--top",
        type=int,
        default=None,
        help="Number of most frequent domains to display."
    )

    args = parser.parse_args()

    if not args.input_file.is_file():
        parser.error(f"File not found: {args.input_file}")

    if args.top is not None and args.top <= 0:
        parser.error("--top must be a positive number.")

    counts = count_domains(args.input_file)

    # Sort domains by frequency in descending order.
    ranked = counts.most_common(args.top)

    for domain, frequency in ranked:
        print(f"{domain}: {frequency}")


if __name__ == "__main__":
    main()
```

## 4. شرح طريقة عمل الكود (Code Explanation)

يتكون البرنامج من مجموعة من الدوال، ولكل دالة وظيفة محددة:

**1. استيراد المكتبات (Libraries):**

- `argparse`: لاستقبال اسم الملف والخيارات من سطر الأوامر.
- `Counter`: لحساب عدد مرات تكرار كل نطاق.
- `Path`: للتعامل مع مسارات الملفات والتحقق من وجودها.
- `urlparse`: لتحليل روابط URL واستخراج اسم المضيف (Hostname).

**2. دالة normalize_domain():**

تستقبل رابط URL وتقوم بالخطوات التالية:

- إزالة المسافات الزائدة والتحقق من أن السطر غير فارغ.
- إضافة بروتوكول افتراضي `http://` عند عدم وجود بروتوكول.
- تحليل الرابط باستخدام `urlparse`.
- استخراج اسم المضيف باستخدام `parsed.hostname`.
- تحويل اسم النطاق إلى أحرف صغيرة باستخدام `lower()`.
- إزالة البادئتين `www.` و`m.` مع الاحتفاظ ببقية النطاقات الفرعية.
- التحقق بشكل أولي من صحة تنسيق النطاق.
- إعادة اسم النطاق الصحيح، أو `None` إذا كان الرابط غير صالح.

**3. دالة count_domains():**

تقوم بفتح الملف وقراءته سطراً بسطر باستخدام حلقة `for`، ثم تستدعي دالة `normalize_domain()` لمعالجة كل رابط.

إذا تم استخراج نطاق صالح، يتم تحديث عدّاده باستخدام `Counter`.

**4. الدالة main():**

تمثل نقطة البداية الرئيسية للبرنامج، وتقوم باستقبال اسم الملف من المستخدم، والتحقق من وجوده، ثم استدعاء دالة حساب التكرارات.

بعد ذلك تستخدم `most_common()` لترتيب النطاقات تنازلياً حسب عدد مرات ظهورها، وتطبع النتائج.

## 5. التعقيد الزمني والمكاني (Time and Space Complexity)

**أولاً: التعقيد الزمني (Time Complexity)**

يمكن تحليل أداء البرنامج من خلال مرحلتين:

- **قراءة البيانات ومعالجتها:** يتم المرور على كل سطر مرة واحدة، واستخراج النطاق وتحديث `Counter` بمتوسط زمن \(O(1)\) لكل عملية تحديث. لذلك تبلغ كلفة هذه المرحلة تقريباً \(O(N)\)، بافتراض أن طول الرابط محدود.
- **ترتيب النتائج:** تستخدم الدالة `most_common()` لترتيب النطاقات حسب التكرار، وتبلغ كلفة الترتيب الكامل \(O(U \log U)\).

حيث:

- \(N\): عدد الروابط الموجودة في الملف.
- \(U\): عدد النطاقات الفريدة بعد توحيدها.

إذن التعقيد الزمني الإجمالي هو:

\[
O(N + U \log U)
\]

**ثانياً: التعقيد المكاني (Space Complexity)**

لا يتم تحميل جميع الروابط إلى الذاكرة، بل تتم قراءتها سطراً بسطر.

يتم تخزين النطاقات الفريدة وعدد مرات ظهورها فقط داخل `Counter`، لذلك يعتمد استهلاك الذاكرة على عدد النطاقات الفريدة وليس على العدد الإجمالي للروابط.

إذن التعقيد المكاني هو:

\[
O(U)
\]

حيث \(U\) هو عدد النطاقات الفريدة.

وهذا يجعل الحل مناسباً لمعالجة الملفات الكبيرة، لأنه لا يحتاج إلى تخزين مليون رابط في الذاكرة دفعة واحدة.


## 6. اختبار الكود (Testing)
بعد الانتهاء من كتابة الكود، قمت باختباره باستخدام ملف العينة `battle_urls_sample.txt` المرفق مع الوظيفة، وذلك للتأكد من صحة استخراج النطاقات وحساب عدد مرات تكرارها.

### أمر تشغيل البرنامج (Execution Command)
تم تشغيل البرنامج من خلال Terminal باستخدام الأمر التالي:

```bash
python solution.py battle_urls_sample.txt
```
يقوم هذا الأمر بتشغيل ملف `solution.py` وتمرير ملف الروابط `battle_urls_sample.txt` إليه كمدخل، ليبدأ البرنامج بمعالجة الروابط واستخراج النطاقات وحساب تكرارها.

### نتائج الاختبار (Test Results)
بعد تنفيذ الأمر السابق، ظهرت النتائج التالية:

```text
kaggle.com: 6
stackoverflow.com: 5
wikipedia.org: 5
sharafai.example: 5
huggingface.co: 4
youtube.com: 4
arxiv.org: 4
medium.com: 3
github.com: 2
docs.python.org: 2
```
تم حفظ النتائج أيضاً في ملف `results.txt` للاحتفاظ بمخرجات الاختبار.

### ملاحظات على النتائج
- تم استخراج 10 نطاقات فريدة من ملف العينة.
- تم حساب عدد مرات ظهور كل نطاق بشكل صحيح.
- ظهرت النتائج مرتبة تنازلياً حسب عدد مرات التكرار.
- تم توحيد النطاقات التي تحتوي على البادئتين `www.` و`m.`.
- تم الاحتفاظ بالنطاقات الفرعية الأخرى مثل `docs.python.org`.

وبناءً على الاختبار، عمل البرنامج بنجاح على ملف العينة وأنتج النتائج المتوقعة.

## 7. تقييم الحل (Solution Evaluation)
بعد اختبار البرنامج باستخدام ملف العينة، تم تقييم الحل وفق المعايير التالية:
### 1. صحة الكود (Code Correctness)
عمل البرنامج بنجاح، واستخرج 10 نطاقات فريدة، وحسب عدد مرات تكرارها دون أخطاء.

### 2. الكفاءة (Efficiency)
يعتمد البرنامج على قراءة الملف سطراً بسطر، مما يقلل استهلاك الذاكرة. التعقيد الزمني للمعالجة هو تقريباً \(O(N)\)، مع تكلفة إضافية لترتيب النتائج، والتعقيد المكاني هو \(O(U)\).

### 3. الحالات الخاصة (Edge Cases)
يتعامل البرنامج مع `http` و`https`، ويزيل `www.` و`m.`، ويحافظ على النطاقات الفرعية الأخرى، كما يتجاهل الأسطر الفارغة وبعض الروابط غير الصالحة.

### 4. جودة الأمر (Prompt Quality)
كان البرومبت واضحاً ومنظماً، وحدد المهمة والمتطلبات التقنية وشروط الكفاءة والتعامل مع الحالات الخاصة.

----------------------------------------------------------------------------------------------------



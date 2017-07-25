# API Reference
Includes sections outlining the API of SimpleHook.

# Detour Class
Represents a detour (activated or not) to a program.

## Declaration
Detours can be declared without arguments or with `from` and `to` arguments which will be copied into the private variables `from_address` and `to_address`.

```cpp
#include "SimpleHook.hpp"

Detour MyDetour;
Detour MyOtherDetour(0x12345678, 0xDEADBEEF);
```

## `SetFrom(void * value);`
Sets `from_address` variable to one passed.

Parameters:
1. `value` represents the value `from_address` will be set to.

Return value:
- None

Use:
```cpp
#include "SimpleHook.hpp"

void FromThis();

int main() {
	Detour MyDetour;
	Detour.SetFrom(FromThis);
}
```

## `SetTo(void * value);`
Sets `to_address` variable to one passed.

Parameters:
1. `value` represents the value `to_address` will be set to.

Return value:
- None

Use:
```cpp
#include "SimpleHook.hpp"

void ToThis();

int main() {
	Detour MyDetour;
	Detour.SetTo(ToThis);
}
```

## `GetFrom();`
Returns the value current held in the `from_address` variable.

Parameters:
- None

Return type:
- `void *`

Use:
```cpp
#include "SimpleHook.hpp"

int main() {
	Detour MyDetour;
	. . .
	auto ret = MyDetour.GetFrom();
}
```

## `GetTo();`
Returns the value current held in the `to_address` variable.

Parameters:
- None

Return type:
- `void *`

Use:
```cpp
#include "SimpleHook.hpp"

int main() {
	Detour MyDetour;
	. . .
	auto ret = MyDetour.GetTo();
}
```

## `Hooked();`
Specifies whether the `Detour` has been created or not, returns `TRUE` or `FALSE` accordingly.

Parameters:
- None

Return type:
- `BOOL`

Use:
```cpp
#include "SimpleHook.hpp"
#include <iostream>

int main() {
	Detour MyDetour;
	. . .
	if (MyDetour.Hooked())
		std::cout << "Hooked!";
	else
		std::cout << "Not hooked.";
}
```

## `Create(DWORD size, LPVOID backup, BOOL call);`
Activates and creates the detour, optionally creates a backup. If successful `TRUE` is returned, else `FALSE`.

Parameters:
1. `size` (default `5`) represents the amount of bytes to backup.
2. `backup` (default `NULL`) represents where to plonk the backup. (setting to `NULL` will result in no backup being made, whatever the value of `size`).
3. `call` (default `FALSE`) represents whether to place a CALL (`FALSE`) or a JMP (`TRUE`).

Return type:
- `BOOL`

Use:
```cpp
#include "SimpleHook.hpp"
#include <iostream>

void DetourMe(); // function to detour
void MyHook(); // function to detour to

int main() {
	Detour MyDetour(DetourMe, MyHook);
	
	const int BackupSize = 5; // amount of bytes to backup
	char MyBackup[BackupSize]; // var to store backup
	BOOL Call = FALSE; // set to TRUE for a CALL to be placed instead of a JMP

	BOOL Successful = MyDetour.Create(BackupSize, &MyBackup, Call);
	if (Successful)
		std::cout << "Success!";
	else
		std::cout << "Failed, error code: " << GetLastError();
	std::cin.get();
}
```

## Remove(DWORD size, LPCVOID restore);
Removes a detour, optionally restores backup. Returns `TRUE` if successful, else `FALSE`.

Parameters:
1. `size` (default `5`) represents the amount of bytes to restore.
2. `restore` (default `NULL`) represents what to write over the detour. (setting to `NULL` will not perform a restore).

Return type:
- `BOOL`

Use:
```cpp
#include "SimpleHook.hpp"
#include <iostream>

void DetourMe(); // function to detour
void MyHook(); // function to detour to

int main() {
	Detour MyDetour(DetourMe, MyHook);
	
	const int BackupSize = 5; // amount of bytes to backup
	char MyBackup[BackupSize]; // var to store backup
	. . .
	BOOL Successful = MyDetour.Remove(BackupSize, &MyBackup);
	if (Successful)
		std::cout << "Removal successful!";
	else
		std::cout << "Removal failed, error code: " << GetLastError();
	std::cin.get();
}
```
# How to implement `enseignant.c`

This guide walks through the teacher operations from scratch. Start with
`#include "school.h"` to use the database helpers, constants, and record
structures declared in the shared header.

## 1. Append notes and absences

- For `enseignant_record_note`, format the `double` into a small string with
  `snprintf(..., "%.2f", valeur)`. Build a `MAX_COLS` row containing `NOTE`,
  student ID, module ID, the formatted grade, and five empty fields. Return
  the result of `db_append_row`.
- For `enseignant_record_absence`, format the hours and justified flag as
  decimal strings. Build a row containing `ABSENCE`, student ID, module ID,
  date/time, hours, justified flag, and three empty fields. Return the append
  result.

For example, format a grade to two decimal places before saving it:

```c
char note_buf[32];
snprintf(note_buf, sizeof(note_buf), "%.2f", valeur);
const char *row[MAX_COLS] = {
    "NOTE", etudiant_id, module_id, note_buf, "", "", "", "", ""
};
return db_append_row(row);
```

## 2. Format the teacher's student overview

In `enseignant_format_students`:

1. Clear the output buffer, open `DB_PATH`, and write an error message into
   the output if it cannot be opened.
2. Scan `MODULE` rows and save the IDs, names, and filiere IDs for modules
   assigned to the requested teacher. Keep the module count bounded by the
   fixed arrays.
3. If there are no assigned modules, return a helpful message.
4. Write the table heading. For each assigned module, scan students in that
   module's filiere.
5. For each student, scan the database again to find matching `NOTE` rows
   and total matching `ABSENCE` hours for that student and module.
6. Display the grade (or `No Note`) and either `Present` or the total absent
   hours. Append rows with `snprintf`, tracking the output offset and checking
   that the buffer still has space.
7. Close the file.

The grade and absence totals are matched to both the student and module:

```c
if (strcmp(c2[0], "NOTE") == 0 &&
    strcmp(c2[1], sid) == 0 &&
    strcmp(c2[2], mod_ids[m]) == 0) {
    snprintf(note_str, sizeof(note_str), "%s/20", c2[3]);
} else if (strcmp(c2[0], "ABSENCE") == 0 &&
           strcmp(c2[1], sid) == 0 &&
           strcmp(c2[2], mod_ids[m]) == 0) {
    abs_hours += atoi(c2[4]);
}
```

The shared `split_csv_row` helper edits its input line in place. Copy any
column values that must survive another read or scan into local arrays first.

## 3. Load teacher-owned module and student context

For the separate Notes and Presence lists, define small internal structures
for module IDs/filiere IDs and student IDs/names/filiere IDs. A context-loading
helper scans the CSV once, collecting:

- Modules assigned to the current teacher.
- Students and their filiere IDs.

Return an error if the database cannot be opened. Keep both result arrays
bounded by their capacities.

Add a matching helper that checks both relationships: the record's module
belongs to the teacher, and the student belongs to that module's filiere.
Return the matching student information so list functions can show names.

## 4. List notes and absences separately

Implement `enseignant_list_notes` and `enseignant_list_absences` with the same
scan pattern:

1. Load the teacher's module/student context.
2. Open the CSV and scan lines, counting the zero-based index of records of
   the requested type.
3. Ignore all other record types. For a `NOTE` or `ABSENCE`, use the matching
   helper before returning it to the UI.
4. Stop adding results when the caller's capacity is reached.
5. Fill the public result structure declared in `school.h`, including the
   type-specific record index. Notes include grade; absences include date,
   duration, and justified flag.
6. Close the CSV and return the number of records, or `-1` for an I/O error.

For notes, the index is recorded before advancing to the next `NOTE` row:

```c
if (strcmp(cols[0], "NOTE") != 0) continue;
TeacherStudentRef *student = NULL;
if (result_count < capacity &&
    teacher_record_context_matches(cols[1], cols[2], modules, module_count,
                                   students, MAX_TEACHER_RECORDS, &student)) {
    TeacherNoteRecord *record = &records[result_count++];
    record->record_index = record_index;
}
record_index++;
```

## 5. Update a selected record without appending a duplicate

Create one internal replacement helper shared by note and absence updates:

1. Open the database for reading and `database.tmp` for writing.
2. Keep the original raw line before splitting it into columns.
3. Count only records of the requested type. Replace a row only when its
   type-specific index, student ID, and module ID match the selection.
4. For absence edits, also compare the saved old date/time before replacing
   it. This prevents accidentally changing a different absence record.
5. Write every nonmatching line unchanged. Format the replacement in the same
   column layout as a normal database row.
6. Close the streams and check for read/write errors. If replacement did not
   happen, discard the temporary file and report failure.
7. Rename the original database to a backup, rename the temporary file into
   place, and restore the backup if that rename fails. Remove the backup only
   after a successful replacement.

`enseignant_update_note` formats the new grade and calls the helper.
`enseignant_update_absence` formats duration and justification, then passes
the old and new date/time values to the helper.

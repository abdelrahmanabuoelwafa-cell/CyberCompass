CYBERCOMPASS — PHOTOSHOP WORKING FILES
==============================================================================
Purpose : keep the layered working files and originals out of the website root.
Owner   : every member who edits an image.

FOLDER STRUCTURE
------------------------------------------------------------------------------
  photoshop/
    originals/
      member1/   untouched source photos
      member2/
      member3/
      member4/
      member5/
      member6/
    member1/     layered .psd files
    member2/
    member3/
    member4/
    member5/
    member6/
    before-after/
      image1-before.jpg
      image1-after.jpg
      ...

RULES
------------------------------------------------------------------------------
  1. Never edit the original file. Duplicate it, then edit the copy.
  2. Save the layered file as .psd, not flattened, so the work is provable.
  3. Name the .psd the same as the final export:
       photoshop/member5/image1.psd
       images/edited/member5/image1-edited.jpg
  4. Export the web image to images/edited/memberN/.
  5. Keep before/after pairs the same size and crop.
  6. Do not upload .psd files to the live site. They are for submission only.
  7. Document each edit in documentation/photoshop-techniques.txt.

DO NOT COMMIT
------------------------------------------------------------------------------
  - Photoshop scratch files (*.tmp)
  - Bridge cache folders
  - Duplicate exports with names like "final-final.jpg"
  - Any file over 25 MB unless the professor asks for it

BEFORE & AFTER SECTION
------------------------------------------------------------------------------
  The #before-after section is unassigned. When an owner is chosen, that owner
  fills photoshop/before-after/ and the matching rows in
  documentation/photoshop-techniques.txt.

CHECKLIST BEFORE SUBMISSION
------------------------------------------------------------------------------
  [ ] Every final image has a matching .psd.
  [ ] Every original is in photoshop/originals/memberN/.
  [ ] Every before/after pair has identical dimensions.
  [ ] No real company logos or personal data in any image.
  [ ] documentation/image-sources.txt is complete.
  [ ] documentation/photoshop-techniques.txt is complete.

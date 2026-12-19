Summary of the bugs found in MIME::Base32 1.303, the branches that fix them, and how they affect [URI](https://metacpan.org/dist/URI), the only dist of consequence that depends on this one.

## Bugs and branches

| # | Bug | Branch | Based on |
|---|-----|--------|----------|
| 1 | Decoders don't strip `=` padding. `decode_base32("MZXW6===")` returns `foo` followed by 3 junk bytes. | [`graham/decode-padding`](https://github.com/plicease-pr/MIME-Base32/tree/graham/decode-padding) | `master` |
| 2 | A newline, space or any other character outside the alphabet scrambles everything after it. The `s/000(.....)/$1/g` regex runs over the whole bit string and only stays aligned to 8-bit boundaries while every character is valid. | [`graham/decode-invalid-chars`](https://github.com/plicease-pr/MIME-Base32/tree/graham/decode-invalid-chars) | `master` |
| 3 | Invalid characters end up in the output (`decode_base32("M1ZXW6")` returns `61 c6 6f 6f`). Same cause and same fix as bug 2. | `graham/decode-invalid-chars` | `master` |
| 4 | Encoders don't add the `=` padding that RFC 3548 section 5 requires. `encode_base32("foo")` returns `MZXW6` rather than `MZXW6===`. | [`graham/encode-padding`](https://github.com/plicease-pr/MIME-Base32/tree/graham/encode-padding) | `graham/decode-padding` |
| 5 | Encoding characters above 255 only warns (`Character in 'B' format wrapped`) and returns wrong output. | [`graham/wide-char`](https://github.com/plicease-pr/MIME-Base32/tree/graham/wide-char) | `master` |

### What the fixes do

* **Bug 1:** the decoders treat the first `=` as the end of the data, as `MIME::Base64` does.
* **Bugs 2 and 3:** the decoders skip characters outside the alphabet before decoding, as `MIME::Base64` does. They don't reject them.
* **Bug 4:** the encoders pad output with `=` to a multiple of 8 characters. This changes the output for any input whose length isn't a multiple of 5 bytes. It depends on bug 1's fix, or the module couldn't decode its own output.
* **Bug 5:** the encoders die with `Wide character in subroutine entry`, as `MIME::Base64` does. Strings with the UTF-8 flag on that only hold characters up to 255 still encode as before. Adds `Carp` as a runtime prerequisite.

### Testing

* Each branch puts its new tests in their own file (`t/02-decode-padding.t`, `t/03-decode-invalid-chars.t`, `t/04-encode-padding.t`, `t/05-wide-char.t`), so the branches don't conflict. Each new test was checked to fail without its fix. `t/04` uses the RFC 4648 section 10 test vectors.
* All four branches merge into `master` together without conflicts, and the full test suite passes on the result.
* `Changes` hasn't been updated on any branch yet, to avoid merge conflicts.

## Impact on URI

URI only uses MIME::Base32 in `URI::otpauth`, for the `secret=` parameter of `otpauth://` links (the kind in authenticator QR codes). It decodes the secret when parsing a link and encodes it when building one with `URI::otpauth->new`. A wrong secret there means wrong one-time codes, with no error shown.

URI 5.40's `t/otpauth.t` was run against each branch:

| Bug | Effect on URI with `master` | URI 5.40 with the branch |
|-----|------------------------------|--------------------------|
| 1 | `secret=MZXW6===` decodes to the wrong secret (`foo` plus 3 junk bytes) | **Fixed.** Tests pass. |
| 2/3 | Secrets written in groups, such as `MZXW%206YTB`, decode to the wrong secret | **Fixed.** Tests pass. |
| 4 | No harm. Google's [Key URI Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) says padding should be omitted from `secret=`, and URI relies on the unpadded output. | **Breaks URI.** `URI::otpauth->new` now writes `secret=…======`, and test 89 fails, which compares a parsed link with a newly built one. |
| 5 | A secret with characters above 255 is silently encoded wrong | **Fixed** (now dies). Tests pass. |

## Recommendation

* `graham/decode-padding`, `graham/decode-invalid-chars` and `graham/wide-char` are safe to release, and they fix real problems for URI.
* Don't release `graham/encode-padding` as it is. Either drop it and document that output is unpadded, or make padding opt-in (for example with a separate `encode_base32_padded` function) so the default output doesn't change. Shipping it as it is would need a coordinated URI release that strips the padding itself.

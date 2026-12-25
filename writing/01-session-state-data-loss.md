# The save that edited the wrong record: session state in Web Forms

*How a shared `Session` key silently overwrites data, why nobody notices for months, and how to find and fix every instance of it.*

The examples use the fictional gym app from [webforms-to-blazor-migration](https://github.com/dgrabowski-dev/webforms-to-blazor-migration), which reproduces this defect on purpose.

## The symptom

Every few weeks someone reports that a record "changed by itself". A member's email is now someone else's. Nobody can reproduce it. The audit trail, if there is one, shows the change came from a real user doing a normal save. The ticket gets closed as user error.

## The cause

An edit page needs to remember which record it is editing between the first GET and the postback. A common Web Forms way to do that:

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    if (!IsPostBack)
    {
        Session["EditingMemberId"] = int.Parse(Request.QueryString["id"]);
        // ... load the member into the form
    }
}

protected void SaveButton_Click(object sender, EventArgs e)
{
    var memberId = (int?)Session["EditingMemberId"];
    Db.Execute("dbo.usp_Member_Save", memberId, FirstName.Text, Email.Text /* ... */);
}
```

`Session` belongs to the **browser**, not the page. Every tab shares it. So:

1. Open member 17 in tab A. `Session["EditingMemberId"] = 17`.
2. Open member 42 in tab B. `Session["EditingMemberId"] = 42`.
3. Go back to tab A, which still shows member 17, change the email, press Save.
4. The save reads 42. **Member 42 now has member 17's details.** No error, no warning.

Users of a CRM open records in tabs all day, which is why this happens in production and never in testing: testers work through one record at a time.

## Finding every instance

The bug is a pattern, not a line, so fixing the one page in the ticket leaves the rest. What I search for:

- **Writes to `Session` in `Page_Load`** of pages that also read it in an event handler. Any key holding "the current X" is a suspect.
- **`Session` keys named `Current…`, `Selected…`, `Editing…`.**
- **Static fields on page classes**, which are worse: shared by every user, not just every tab.
- **`Cache` or `Application` used for per-user state.**

For each hit, ask: *if two tabs did this at once, which value would the second one read?*

## The fix

The identity of the record being edited belongs **to the page**, so it should travel with the page:

| Option | When |
|---|---|
| Keep it in the URL (`MemberEdit.aspx?id=17`) and read it on postback | The page already has it in the query string, which is the usual case |
| `ViewState["MemberId"]` | The id should not be in the URL |
| A hidden field, signed or checked server-side | Only with an authorisation check on save |

Whichever is used, the save must **check that the user may edit that record**, because a value that comes back from the browser can be changed.

A second safety net catches the case where two people (not two tabs) edit the same record: a `rowversion` column, sent with the form and checked in the `UPDATE ... WHERE MemberId = @Id AND RowVersion = @RowVersion`. Zero rows updated means someone else saved first: show that, and do not overwrite.

## In the rewrite

In Blazor the record id is a route parameter (`/members/{MemberId:int}`), so each tab has its own. The state lives in the page's URL, which is exactly the lifetime it needs.

## What I took from it

- "Can't reproduce" plus "changed by itself" is a concurrency bug until proven otherwise.
- Fix the pattern across the codebase, not the page in the ticket.
- Put the state where its lifetime is: per page, per user, or per application. `Session` is per browser, which is almost never what an edit page wants.

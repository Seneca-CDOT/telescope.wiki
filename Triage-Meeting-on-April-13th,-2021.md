NOTES FOR TRIAGE MEETING ON APRIL 13TH, 2021

#2033:
- Found a bug related to the icon not displaying in iOS. Asked Tony for updates to this PR

#2035:
- Asked Minh for update on this PR, has been stalled for a very long time

#2076:
- Left a comment inquiring about the purpose of this PR and whether we should continue to work on this or not

#2076:
- Rebased, dependent on #2116

#2116:
- Worked fine, has a test fail unrelated to the PR, but dependent on the time being equal in one of the tests. Will probably merge this, and fix the test in a follow-up issue.

#2130:
- Going to implement changes requested by Pedro, will be ready for a follow-up review afterwards

#2132:
- Failing on a missing dependency build 

#2136:
- Ready to go, title fixed. Failing on firebase dependency

#2133:
- Ready to go, waiting to see if CI will work


ISSUES:

#2135:
- Assigned to Anton

#2134:
- PR by Abdul is up, currently working on writing tests, but is otherwise good to go

#2131:
- Assigned to Abdul
- Waiting to see if #1801 will fix this issue

#2121:
- 2 main headers are used here, the link header and the x-count header, and issue is focused on those headers needing to be explicitly mentioned. Needs to be Auditted
- Mo said he'll handle this issue if not picked up by the end of this week

#2120:
- Assigned to Anton
- Plan for testing will revolve around Mo's 2009 Macbook Pro since it's an underpowered machine

#2117:
- Found a bug that involves deep linking the author url. Will file a follow-up for this issue

#2112:
- Involves the invisible div tag that appears that affects the scroll-snap and the navbar 

#2111:
- Calvin's working on this atm. Will wait on updates here

#2110:
- Dependent on the SearchBar redesign PR landing, blocked for now.

#2109:
- Static assets aren't rendering on the parser service url.
- Assigned to Yuan

#2014:
- Assigned to Abdul, PR is almost ready to be made
- Issue is in the search service sending the wrong url for the posts, should use the post service url

#1983:
- Assigned to Royce
- PR will be up for 2.0

#1956:
- Assigned to a new contributor, Meneguini.
- Left a comment making sure he felt comfortable and if he needed any help with the issue

#1938:
- Was waiting on Redis being moved to Satellite, can now be worked on
- Assigned to Abdul

#1936:
- Mo plans on updating his cache control PR on Satellite to fix this issue

#1934:
- Assigned to Josue
- Involves rate limiting to our microservices to make sure they don't get spammed.


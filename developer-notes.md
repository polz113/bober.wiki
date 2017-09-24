# Project structure

The competition system consists of multiple Django applications. An up-to-date overview can be found
[here](https://github.com/polz113/bober/tree/master/django/bober).

The core functionality (as of 2017) which should never break consists of:
  1. The login/start competition page at competition/<competition_slug>/ (bober_simple_competition.views.CompetitionCompete)
  2. The competition at simple/compete/<competition_questionset_id>/resources/competition.html (bober_simple_competition.views.competition_index, bober_simple_competition.views.competition_resources, bober_simple_competition.views.competition_data, bober_simple_competition.views.server_time, bober_simple_competition.views.submit_answer, bober_simple_competition.views.finish_competition)
  3. The teacher overview pages at competition/<competition_slug>/overview (bober_simple_competition.views.CompetitorUpdateJson, bober_si.views.TeacherOverview, views.SchoolCodesCreate, bober_paper_submissions.views.JuniorResults, bober_paper_submissions.views.mentorship_list)
  4. The diploma generating views (bober_si.views.mentor_recognition_pdf, bober_si.views.school_awards_pdf)

All other parts may occasionally break.

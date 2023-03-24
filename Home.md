Welcome to the RIM wiki!
ToDO:
* ADD menu items: Import Prj. Save, Save as, Open *.rim **Pending**, due to consider the compatible with other commercial app.
* Test and modify CircularArc::Findpw for the Arc nearly or equal to full circle. Cut into 3 Arcs, find the minimum Offset--> Chainage.
* Rewrite the Transition::Findpw(pt) as p=0 --> t1(Sxy(p,0), Sa(0)),(p1, w1)=t1.Tpw(pt), p=p+p1 --> t2(Sxy(p,0), Sa(p)),(p2, w2)=t2.Tpw(pt)...loop until pn<0.000001.
* Implement TrackCenterline::Findxy, OK.
* Implement TrackCenterline::Findpw, OK.
* Implement TrackCenterline::Finda, OK.
* Implement TrackCenterline::Findr, OK.
* Implement TrackCenterline::FindCant, //needs to add member variable enum Curve type or ptID: TT, TS, SC...
* Implement TrackCenterline::FindLocalChainage(ContinuousChainage), 
* Implement TrackCenterline::FindContinuousChainage(LocalChainage), 

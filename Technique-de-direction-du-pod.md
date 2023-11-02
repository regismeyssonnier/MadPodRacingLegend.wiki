# 1. Direction du pod

La direction du pod se fait en choisissant l'individu de la population de l'algorithme génétique qui est le plus proche du checkpoint suivant.

Voici le code totale de cette sélection. 💯 

```c++
            float ds = 1000;
            Vector2 dv = {this->checkpoints[sm.check_point].x - sm.pos.x, this->checkpoints[sm.check_point].y - sm.pos.y};
            float nrm = norme1(dv);
            dv.x = (dv.x / nrm) * ds;
            dv.y = (dv.y / nrm) * ds;

            float nrms = norme1(sm.speed);
            Vector2 dsp = {sm.speed.x / nrms, sm.speed.y / nrms};
            dsp.x *= ds;
            dsp.y *= ds;

            Vector2 steering = {dv.x - dsp.x, dv.y - dsp.y};
            float angle = abs(get_angle(dv, sm.speed));
            int speed = norme1(steering);
            float vspeed = norme1(sm.speed);

            sm.score = sm.check_pass * 30000  - d -speed ;
            //sm.score = (float)sm.score *  (1.0f - (angle+0.000001) / 90.0f);
                      
        
            if (sm.score > sol.vsol[sol.turn].score || start) {
                //cerr << "steering " <<  speed << endl;
                //cerr << angle_act << endl;
                if(sol.turn == 0)
                    maxsteer = speed;
                sol.vsol[sol.turn] = sm;
                sol.vsol[sol.turn].thrust = (float)sm.thrust * abs((1.0f - (speed) / 2000.0f));
                if(d <= (vspeed * 1500.0f / 600.f)  && abs(angle_act) >= 30){
                    sol.vsol[sol.turn].thrust = 0;

                }
                if(sol.vsol[sol.turn].thrust < 0) sol.vsol[sol.turn].thrust = 0;
                if(sol.vsol[sol.turn].thrust > 200) sol.vsol[sol.turn].thrust = 200;
                population[ind].score=max(population[ind].score, sm.score);
                
            }




```

# 2. Heuristique de sélection

Ce morceau de code `sm.score = sm.check_pass * 30000  - d -speed ;` permet la sélection de l'individu le meilleur.

On multiplis le nombre de checkpoint passé du pod a un facteur auquel on soustrait la distance au checkpoint suivant et la norme du vecteur de **steering**.

Le steering est très important pour la direction, la stabilité et l'agilité du pod. 

# 3. Steering 

Le steering,  c'est la différence entre le vecteur vitesse normalisé et le vecteur direction (entre nous et le checkpoint).

Voici une image qui le détaille très bien.

![steering_forces](https://github.com/regismeyssonnier/MadPodRacingLegend/assets/67794100/9b71db72-9689-47bc-9c19-edd43b80454e)

Voici le pseudo code du steering:

****`desired_velocity = normalize(target - position) * max_velocity`****

****`steering = desired_velocity - velocity`****

Look at the code for more precision. It's a calcul very complicated to understand.

# 4. Performance

I obtain better performance with the ussage of the steering in my implementation. The pod pass easily the checkpoint with the finest way.


